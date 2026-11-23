---
title: ElGamal Encryption
aliases:
  - ElGamal Public-Key Encryption
  - ElGamal Cryptosystem
tags:
  - cryptography
  - asymmetric-cryptography
  - public-key-encryption
  - discrete-logarithm
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ElGamal Encryption

> [!info]+ Key idea
>
> ElGamal encryption is a public-key encryption scheme whose security rests on the difficulty of the discrete logarithm problem in a finite cyclic group. It encrypts a message by multiplying it with a shared secret raised from the recipient's public key, and it needs fresh randomness for every message.

## Introduction and history

ElGamal encryption was published by Taher ElGamal in 1985 in a paper titled "A Public Key Cryptosystem and a Signature Scheme Based on Discrete Logarithms." It was one of the first practical public-key encryption systems built on the discrete logarithm problem (DLP) rather than on integer factorization, which is what [[Introduction-to-RSA|RSA]] uses. The same paper also introduced the related [[ElGamal-Signatures|ElGamal signature scheme]], so the name refers to a family of constructions rather than to a single algorithm.

The scheme is important for three reasons. First, it was the first encryption system to derive its security from the discrete logarithm problem in a way that had a clean, provable structure. Second, it is a direct ancestor of modern elliptic-curve integrated encryption schemes, because the same "multiply the message by a shared secret" idea works in any group where the DLP is hard, including elliptic-curve groups. Third, its design teaches a lesson that applies far beyond itself: public-key encryption that is only secure against a passive eavesdropper is not automatically safe against an attacker who can submit chosen ciphertexts.

ElGamal encryption is still used in the OpenPGP ecosystem ([[OpenPGP]]) and appears in hybrid encryption constructions such as ECIES (Integrated Encryption Scheme). It is rarely used as a bare primitive in new protocols, because modern designs prefer a [[Key-Encapsulation|key encapsulation mechanism]] combined with authenticated symmetric encryption. Understanding it is nonetheless essential, because the mathematics of [[Diffie-Hellman-Key-Exchange|Diffie-Hellman]], [[Finite-Field-Diffie-Hellman|finite-field DH]], [[Elliptic-Curve-Diffie-Hellman]], and many signature schemes is the same mathematics seen here.

> [!warning]+ Educational parameters only
>
> The small primes and exponents used in the worked example below are chosen so the arithmetic can be followed by hand. They are completely insecure and must never be used for real keys or messages. Production systems use standardized groups and parameters from sources such as NIST SP 800-56A Rev. 3.

## The mathematical setting

ElGamal works in a finite cyclic group $G$ of order $n$ with a generator $g$. A group is cyclic if every element can be written as $g$ multiplied by itself some number of times; the generator $g$ is an element whose powers produce the whole group. The order $n$ is the number of elements in the group. In the original formulation, $G$ is the multiplicative group of integers modulo a large prime $p$, written $\mathbb{Z}_p^{*}$, which has order $p-1$, and $g$ is a generator of that group.

The security assumption is the discrete logarithm problem, covered in [[Discrete-Logarithm-Problem]]. Given $g$ and $h = g^x \bmod p$, finding the exponent $x$ is believed to be computationally hard when $p$ is large and chosen correctly. A slightly stronger assumption, the Decisional Diffie-Hellman assumption (DDH), says that $g^{xy}$ cannot be distinguished from a random group element even when $g^x$ and $g^y$ are known. ElGamal encryption needs the DDH assumption for its standard confidentiality proof.

The group must be chosen carefully. A prime $p$ is used with a large prime-order subgroup, so that elements do not leak information through small subgroups. If the group order has small factors, an attacker can learn partial information about secrets through the Pohlig-Hellman algorithm. Safe primes, where $p = 2q + 1$ with $q$ also prime, were historically used to provide a large prime-order subgroup. Modern practice favors standardized groups, or elliptic curves such as those in [[Curve25519]], where subgroup issues are handled by design.

### Notation used in this note

- $p$ is a large prime defining the field $\mathbb{Z}_p$.
- $g$ is a generator of a prime-order subgroup of $\mathbb{Z}_p^{*}$.
- $q$ is the prime order of that subgroup.
- $x$ is the private key, a secret integer with $1 \le x \le q-1$.
- $h = g^x \bmod p$ is the public key.
- $m$ is the plaintext, encoded as a group element.
- $r$ is a fresh random exponent chosen by the sender for each encryption.
- $c_1$ and $c_2$ are the two parts of the ciphertext.

## How the scheme works

### Key generation

The recipient chooses a private exponent $x$ uniformly at random from $\{1, \dots, q-1\}$ and computes the public value

\[
h \equiv g^{x} \pmod p.
\]

The private key is $x$. The public key is the triple $(p, g, h)$, together with the subgroup order $q$ when it is not implied by the parameter set. Computing $h$ from $x$ is a modular exponentiation, which is fast even for very large numbers. Recovering $x$ from $h$ is the discrete logarithm problem, which is infeasible for well-chosen parameters.

### Encryption

To encrypt a message $m$, the plaintext must first be mapped to an element of the group $G$. In a toy example we can take $m$ to be an integer between $1$ and $p-1$. In real systems a rigorous encoding function is required, because arbitrary byte strings are not automatically group elements. The sender picks a fresh random exponent $r$ and computes

\[
c_1 \equiv g^{r} \pmod p,
\]

\[
c_2 \equiv m \cdot h^{r} \pmod p.
\]

The ciphertext is the pair $(c_1, c_2)$. The value $c_1$ is sometimes called the ephemeral public key, because it is the sender's contribution to a shared secret. The value $c_2$ is the masked message: the message multiplied by $h^r$, which plays the role of a one-time pad in the group.

### Decryption

The recipient, who knows $x$, computes the shared secret from $c_1$ and then removes the mask:

\[
m \equiv c_2 \cdot \left(c_1^{x}\right)^{-1} \pmod p.
\]

Here $\left(c_1^{x}\right)^{-1}$ denotes the modular inverse of $c_1^{x}$ modulo $p$, that is, the number which satisfies $c_1^{x} \cdot \left(c_1^{x}\right)^{-1} \equiv 1 \pmod p$. It exists as long as $c_1$ is not a multiple of $p$, which is guaranteed because $c_1$ is a nonzero group element.

### Why decryption works

The correctness of the scheme follows from a short calculation. Because $h = g^x$, we have

\[
h^{r} \equiv (g^{x})^{r} \equiv g^{xr} \pmod p,
\]

and because $c_1 = g^r$, we have

\[
c_1^{x} \equiv (g^{r})^{x} \equiv g^{rx} \pmod p.
\]

Exponentiation is commutative in the exponent, so $g^{xr} = g^{rx}$. Therefore $h^{r} = c_1^{x}$, and decryption gives

\[
c_2 \cdot (c_1^{x})^{-1} \equiv m \cdot h^{r} \cdot (h^{r})^{-1} \equiv m \pmod p.
\]

This is the same algebraic identity that underlies Diffie-Hellman key agreement, but used to hide a message instead of to agree on a key.

## Worked example with deliberately tiny numbers

Let $p = 23$, $g = 5$, and let the private key be $x = 6$. The value $g = 5$ generates the full multiplicative group modulo 23, which has order 22, so the subgroup in this toy example has order $q = 22$. First compute the public key:

\[
h \equiv 5^{6} \pmod{23}.
\]

We have $5^2 = 25 \equiv 2$, $5^4 \equiv 2^2 = 4$, and $5^6 = 5^4 \cdot 5^2 \equiv 4 \cdot 2 = 8$. So $h = 8$, and the public key is $(23, 5, 8)$.

Suppose the message is $m = 7$ and the sender chooses the random exponent $r = 3$. Encryption computes

\[
c_1 \equiv 5^{3} = 125 \equiv 10 \pmod{23}
\]

because $125 - 5 \cdot 23 = 125 - 115 = 10$. Then

\[
h^{r} \equiv 8^{3} \pmod{23}.
\]

We have $8^2 = 64 \equiv 64 - 46 = 18$, and $8^3 \equiv 18 \cdot 8 = 144 \equiv 144 - 138 = 6$. Therefore

\[
c_2 \equiv 7 \cdot 6 = 42 \equiv 19 \pmod{23}.
\]

The ciphertext is $(c_1, c_2) = (10, 19)$.

Decryption begins by computing $c_1^{x} = 10^{6} \bmod 23$. We have $10^2 = 100 \equiv 100 - 92 = 8$, $10^4 \equiv 8^2 = 64 \equiv 18$, and $10^6 = 10^4 \cdot 10^2 \equiv 18 \cdot 8 = 144 \equiv 6$. The modular inverse of 6 modulo 23 is 4, because $6 \cdot 4 = 24 \equiv 1 \pmod{23}$. Finally,

\[
m \equiv 19 \cdot 4 = 76 \equiv 76 - 69 = 7 \pmod{23},
\]

which recovers the original message. Notice that $h^r \equiv 6$ and $c_1^x \equiv 6$ agree, exactly as the correctness proof predicts.

An eavesdropper who sees $(10, 19)$ but does not know $x$ cannot easily compute $6 = h^r$, because that requires the discrete logarithm of $c_1 = 10$ base $g = 5$, which is $r = 3$. In this toy group the attacker simply tries all 22 possibilities, which is why the example is insecure.

### The danger of reusing the randomness

The value $r$ must be fresh, unpredictable, and never reused. Suppose the same $r$ is used to encrypt two messages $m_1$ and $m_2$ under the same public key. Then the two ciphertexts share the same $c_1$, and their second components are

\[
c_{2,1} \equiv m_1 \cdot h^{r}, \qquad c_{2,2} \equiv m_2 \cdot h^{r} \pmod p.
\]

Dividing gives $c_{2,1} \cdot c_{2,2}^{-1} \equiv m_1 \cdot m_2^{-1} \pmod p$. An attacker who guesses $m_1$ immediately recovers $m_2$, and even without a guess the ratio of the messages is exposed. This is the same class of failure as nonce reuse in symmetric encryption, discussed in [[Nonce-Reuse-Symmetric]].

## Security analysis

Under the Decisional Diffie-Hellman assumption, ElGamal encryption is indistinguishable under chosen plaintext attack (IND-CPA). Informally, an attacker who knows the public key and sees a ciphertext cannot tell which of two candidate messages was encrypted, provided the group and parameters are sound.

ElGamal is not secure under chosen ciphertext attack (IND-CCA2). The problem is malleability. Given a ciphertext $(c_1, c_2)$ for an unknown message $m$, anyone can compute

\[
(c_1, c_2 \cdot t \bmod p)
\]

for a chosen value $t$, and this is a valid encryption of $m \cdot t \bmod p$. Decryption will succeed and produce the modified message. This property makes bare ElGamal unsuitable whenever an attacker can submit ciphertexts to a decryption oracle, and it is why practical systems wrap ElGamal in a construction that adds authentication.

There are three standard ways to fix this. The first is to use a [[Key-Encapsulation|KEM]] plus an authenticated symmetric cipher, so that modified ciphertexts fail authentication. The second is to apply the Fujisaki-Okamoto transform or a similar construction, which re-encrypts and compares on decryption. The third is to use a group and scheme with a built-in CCA2 proof. Modern recommendations favor the first approach, which is what hybrid encryption and protocols such as [[TLS]] do.

### Attack surface and implementation pitfalls

- Small-subgroup attacks: if the group order has small factors, an attacker can encode a message in a small subgroup and learn information about the private key from the decryption result. Validate that all received group elements belong to the correct prime-order subgroup.
- Non-canonical encodings: field elements can have multiple byte encodings in some groups. Reject non-canonical encodings to avoid parsing ambiguities.
- Timing side channels: modular exponentiation with secret exponents must be constant time or use blinding, otherwise timing or power consumption can leak $x$. This is the same concern that applies to [[Side-Channel-Attacks]] against RSA.
- Randomness failures: if $r$ is predictable or repeats, confidentiality collapses. Use a cryptographically secure generator such as Python's `secrets` module, never `random`.
- No integrity: bare ElGamal provides confidentiality only. It does not authenticate the sender or detect tampering. Combine it with a digital signature or a MAC.

## ElGamal compared with RSA

| Property | ElGamal encryption | RSA |
|---|---|---|
| Hard problem | Discrete logarithm, DDH for IND-CPA | Integer factorization, RSA problem |
| Key generation | Choose exponent $x$, compute $h = g^x \bmod p$ | Choose primes $p, q$, compute $n = pq$ and $e, d$ |
| Ciphertext size | Two group elements, about twice the message group size | One integer modulo $n$ |
| Randomized | Yes, fresh $r$ for every message | With OAEP padding, yes |
| Malleability | Malleable without additional protection | Raw RSA is malleable, OAEP fixes this |
| Typical modern use | OpenPGP, ECIES-style hybrid schemes | Key transport, signatures, certificates |

Both systems are now usually deployed as part of hybrid encryption, where a randomly generated symmetric key is encapsulated with the public-key scheme and the actual data is encrypted with a fast authenticated symmetric cipher such as AES-GCM. See [[Public-Key-Encryption]] and [[Hybrid-Post-Quantum-Key-Exchange]] for the general pattern.

## Relationship to other schemes

ElGamal encryption and the [[ElGamal-Signatures|ElGamal signature scheme]] share keys but not security proofs. Using the same key pair for both encryption and signing is dangerous in general and should be avoided unless a scheme is specifically designed for it. [[DSA]] is a standardized variant of the ElGamal and Schnorr signature ideas, and [[ECDSA]] applies the same algebra in elliptic-curve groups. The quantum threat to all of these schemes is explained in [[Quantum-Computing-and-Cryptography]]: Shor's algorithm would break the discrete logarithm problem on a sufficiently large quantum computer, which motivates [[Post-Quantum-Cryptography]] and lattice-based alternatives such as [[ML-KEM]].

## Encoding messages as group elements

A detail that is easy to overlook in toy examples is that the plaintext must be an element of the group before encryption can begin. In the multiplicative group modulo a prime $p$, a valid message is an integer $m$ with $1 \le m \le p-1$. A byte string is not automatically a group element, and a message whose integer interpretation is divisible by $p$ has no modular inverse, so decryption would fail or leak information.

Real systems therefore define a rigorous encoding function. One approach maps the message to a field element, then raises it to the cofactor of the prime-order subgroup so that it lands inside the subgroup. Another approach uses an encoding map designed for elliptic curves. In either case the encoding must be reversible, must produce a unique representative, and must be checked on decryption. A careless encoding can turn a mathematically sound scheme into a vulnerable one, because the group operation may reveal structure about how messages were mapped.

Because a group element can only carry a limited number of bits, ElGamal encryption is almost never used to encrypt an entire file or message directly. The standard pattern is hybrid encryption: encrypt a fresh symmetric key with the public-key scheme, then encrypt the data with an authenticated symmetric cipher such as AES-GCM. The symmetric side provides speed and integrity; the public-key side provides key delivery. This is the structure used by integrated encryption schemes and by the KEM constructions discussed in [[Key-Encapsulation]].

## From ElGamal to integrated encryption schemes

Integrated Encryption Scheme, abbreviated ECIES when instantiated on elliptic curves and DHIES in finite fields, applies the ElGamal idea with modern hardening. Suppose the recipient has a public point $Q = dG$, where $d$ is the private key. The sender chooses a random $r$, computes the shared point $S = rQ$, and passes $S$ through a key derivation function to obtain a symmetric key. The data is encrypted with an authenticated mode, and the sender transmits $rG$ together with the ciphertext and authentication tag.

The differences from bare ElGamal are significant. The symmetric cipher handles messages of arbitrary length, the authentication tag prevents the malleability described earlier, and a proper KDF with domain separation binds the derived key to the protocol context. The same conceptual structure underlies hybrid post-quantum deployments: replace the elliptic-curve operation with a KEM such as ML-KEM and combine secrets as in [[Hybrid-Post-Quantum-Key-Exchange]].

```mermaid
flowchart TD
    A["Recipient holds private d and publishes Q as d times G"] --> B["Sender chooses random r and computes S as r times Q"]
    B --> C["Derive symmetric key from S with a KDF"]
    C --> D["Encrypt data with AES-GCM and obtain tag"]
    D --> E["Send r times G plus ciphertext plus tag"]
    E --> F["Recipient computes S as d times rG"]
    F --> G["Derive the same symmetric key"]
    G --> H["Verify tag and decrypt"]
```

The diagram makes clear that the public-key operation only protects a symmetric key. All confidentiality and integrity for the actual message comes from the AEAD cipher, which is why the KDF and authentication steps matter as much as the exponentiation.

## Practical availability

Most mainstream cryptographic libraries do not expose bare ElGamal encryption as a recommended primitive. Python's `cryptography` package and the OpenSSL EVP interface focus on RSA, Diffie-Hellman, elliptic curves, and the newer post-quantum KEMs instead. OpenPGP implementations that support ElGamal generally use a profile with additional constraints rather than the textbook scheme. For new designs, choose a standardized KEM such as [[ML-KEM]] or a well-reviewed ECIES profile and rely on maintained library code rather than implementing the algebra by hand.

## References

- [A Public Key Cryptosystem and a Signature Scheme Based on Discrete Logarithms](https://doi.org/10.1109/TIT.1985.1057074) — Taher ElGamal, IEEE Transactions on Information Theory, vol. 31, no. 4, 1985. Accessed 2026-11-24.
- [Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://doi.org/10.6028/NIST.SP.800-56Ar3) — NIST, Special Publication 800-56A Rev. 3, 2018. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996, chapter 8. Accessed 2026-11-24.
- [OpenPGP Message Format](https://www.rfc-editor.org/info/rfc4880) — IETF, RFC 4880, 2007. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.crcpress.com/Introduction-to-Modern-Cryptography/Katz-Lindell/p/book/9781135358592) — Jonathan Katz and Yehuda Lindell, CRC Press, third edition, 2021. Accessed 2026-11-24.
- [Digital Signature Standard](https://doi.org/10.6028/NIST.FIPS.186-5) — NIST, FIPS 186-5, 2023. Accessed 2026-11-24.
