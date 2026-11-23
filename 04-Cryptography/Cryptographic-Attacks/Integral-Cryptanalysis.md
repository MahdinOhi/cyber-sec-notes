---
title: Integral Cryptanalysis
aliases:
  - Integral Attack
  - Square Attack
  - Summation Cryptanalysis
tags:
  - cryptography
  - cryptanalysis
  - block-ciphers
  - s-boxes
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Integral Cryptanalysis

> [!info]+ Key idea
>
> Integral cryptanalysis exploits the fact that when a set of plaintexts varies in some bytes and is fixed in others, the XOR sum of the corresponding ciphertexts can be zero regardless of the key. This deterministic zero-sum property, first used in the Square attack on AES, distinguishes a cipher from random and can recover key bits.

---

## Definition and Scope

Integral cryptanalysis is a chosen-plaintext structural attack. Instead of looking for statistical biases as in [[Differential-Cryptanalysis]] and [[Linear-Cryptanalysis]], it tracks sets of plaintexts and the sums of the values at each byte position as they pass through the cipher. For certain carefully structured sets, after a fixed number of rounds the sum at selected byte positions becomes zero for every key. This is a deterministic distinguisher.

The most famous example is the Square attack on the block cipher Square and on AES, which exploits that encrypting all 256 values of one state byte (with the other bytes fixed) makes the XOR of all 256 resulting state bytes zero after a few rounds. The attack is mathematical and targets the cipher's structure, in particular bijective S-boxes and the diffusion layer.

> [!warning]+ Classification
>
> Integral cryptanalysis is an algorithm-level attack. It was originally devastating against reduced-round AES and other byte-oriented ciphers such as Square and Camellia, but full AES has enough rounds to resist it. It is a design-evaluation tool today, not a threat to correctly configured modern systems.

---

## Historical Background

Integral cryptanalysis grew out of the Square attack, presented by Joan Daemen, Lars Knudsen, and Vincent Rijmen in 1997 against the block cipher Square. The attack exploited a property called the "Lambda" set: a set of 256 plaintexts in which one byte takes all possible values and the others are constant. After a few rounds, the XOR sum of the bytes at certain positions is zero, a balance property independent of the key.

When Rijndael was designed as the AES candidate, its designers understood this attack and chose a number of rounds that leaves a substantial margin. The term "integral" was later coined to generalize the idea to other groups and operations beyond byte-wise XOR, including addition modulo $2^n$ and other algebraic structures. Knudsen's work on truncated and higher-order differentials is closely related, and higher-order integral distinguishers extend the technique by considering sums over larger multidimensional sets.

---

## Target Algorithms and Protocols

Integral attacks target byte- or word-oriented block ciphers with bijective S-boxes and linear diffusion, notably:

- Square and reduced-round AES. See [[Advanced-Encryption-Standard]].
- Camellia, CLEFIA, and other substitution-permutation and Feistel ciphers with suitable structures.
- Ciphers where a small set of active bytes spreads predictably through the diffusion layer.

They require chosen plaintexts and therefore operate in the [[Chosen-Plaintext-Attacks-Crypto]] model. They do not break full AES or other standard ciphers at their specified round counts.

---

## Required Conditions and Attacker Capabilities

- A chosen-plaintext oracle that can encrypt a structured set of plaintexts.
- A set size matching the word size; for an 8-bit byte cipher this is typically $2^8 = 256$ plaintexts forming a Lambda set or a higher-order set.
- Knowledge of the cipher's diffusion layer to predict how active bytes spread.
- For key recovery, the ability to guess last-round key bytes and check the zero-sum property, plus enough sets to filter wrong guesses.

The attack is data-efficient compared with differential or linear cryptanalysis but applies only to ciphers whose structure supports a zero-sum distinguisher.

---

## Mathematical and Technical Foundation

### Active and passive bytes

Consider the AES state as a $4 \times 4$ matrix of bytes. Define a set of 256 plaintexts in which one byte, say position $(0,0)$, ranges over all 256 possible values while the other 15 bytes are fixed. This is a Lambda set. The varying byte is called active; the others are passive.

Because each byte of a Lambda set takes every value exactly once, the XOR sum over the set is zero:

\[ \bigoplus_{x \in \{0,1\}^8} x = 0 \]

This holds because XORing all 8-bit values pairs each value with its complement. More generally, the sum over all elements of $\mathbb{F}_{2}^8$ is zero.

### Propagation through AES rounds

AES round transformations are described in Module 2 ([[AES-State-Matrix]], [[AES-SubBytes]], [[AES-ShiftRows]], [[AES-MixColumns]], [[AES-AddRoundKey]]). Their effect on a Lambda set:

- SubBytes applies a bijective S-box to each byte independently. Because the S-box is a permutation, the active byte still ranges over all 256 values, so its sum stays zero; passive bytes stay constant.
- ShiftRows moves bytes between positions but does not change their values, so one active byte remains one active byte.
- MixColumns mixes four bytes of each column. After MixColumns, the single active byte's influence spreads to all four bytes of its column, making four active bytes in that column. Crucially, the XOR sum of each of those output bytes remains zero because MixColumns is a linear operation and the sum of an input byte's contributions over the set is zero.
- AddRoundKey XORs a constant, which does not affect zero sums over an even-sized set when the constant is the same for all elements: XORing a fixed key byte into every value of a set whose XOR is zero keeps the XOR zero (because 256 copies of a constant XOR to zero).

After three full AES rounds, the single active byte has diffused to all 16 bytes of the state, and the XOR sum at every byte position is zero. This is the three-round integral distinguisher for AES. In compact form, if $S_i$ denotes the set of state values at byte position $i$ after three rounds:

\[ \bigoplus_{s \in S_i} s = 0 \quad \text{for all } i \]

This property is independent of the secret key, which is what makes it a distinguisher.

### From distinguisher to key recovery

To turn the distinguisher into key recovery, extend it by one round. Suppose after three rounds the state is balanced. In the fourth round, guess the bytes of the last-round key that affect a particular output byte, partially decrypt the ciphertexts, and check whether the resulting state byte sums to zero. The correct key guess restores the balance; wrong guesses produce a roughly random sum.

For AES, the final round lacks MixColumns, so guessing a small number of key bytes (a column of the equivalent last-round key, 4 bytes) suffices to test balance for a target byte. With a few Lambda sets the correct 4-byte guess stands out, and repeating for each byte recovers the whole last-round key, from which the master key follows via the inverse key schedule. The data cost is a handful of Lambda sets, roughly $2^8$ plaintexts each, which is far smaller than differential or linear attacks on comparable rounds.

### Higher-order integrals

The concept generalizes. A set that varies in $d$ bytes over all $2^{8d}$ values gives a $d$-th order integral. Summing over such a set can cancel higher-degree terms of the cipher's algebraic representation, yielding zero-sum properties over more rounds. This connects integral cryptanalysis to higher-order differential cryptanalysis and to algebraic attacks.

---

## Attack Mechanism

- Choose a structured plaintext set: for AES, a Lambda set of 256 plaintexts with one active byte.
- Obtain the corresponding ciphertexts from the chosen-plaintext oracle.
- Verify the distinguisher on the cipher's expected number of rounds by checking balance at intermediate states, or skip directly to key recovery.
- For key recovery, guess the relevant last-round key bytes, partially decrypt the ciphertext set to the balanced state, and compute the XOR sum at the target byte.
- Accept the guess that yields a zero sum; repeat for all byte positions and verify against additional sets.
- Reconstruct the master key from the recovered round key using the key schedule.

---

## Step-by-Step Conceptual Demonstration

Objective: demonstrate the zero-sum property of a Lambda set through a toy byte-wise transformation, offline.

Dependencies: Python 3.11 standard library.

The example builds a set of 256 values varying in one byte, applies a toy bijective substitution and a linear mixing step, and checks that the XOR sum stays zero.

```python
def sbox_byte(x):
    # Educational toy: a simple invertible byte permutation.
    return (x * 3 + 7) % 256  # 3 is invertible mod 256

def linear_mix(a, b, c, d):
    # Educational toy: XOR-based mixing, analogous to MixColumns.
    return (a ^ b ^ c ^ d, d ^ a ^ b ^ c, c ^ d ^ a ^ b, b ^ c ^ d ^ a)

state_set = []
for v in range(256):
    fixed = (17, 42, 99)
    state_set.append((v, fixed[0], fixed[1], fixed[2]))

transformed = []
for s in state_set:
    sub = tuple(sbox_byte(x) for x in s)
    mixed = linear_mix(*sub)
    transformed.append(mixed)

sums = []
for pos in range(4):
    acc = 0
    for state in transformed:
        acc ^= state[pos]
    sums.append(acc)
print("XOR sums per byte position:", sums)
```

`sbox_byte` is a bijective toy substitution, `linear_mix` is a toy linear diffusion, and the final loop checks balance. Expected output: four zeros, illustrating that the zero sum survives the transformations. This is illustrative and not recorded from a verified run; the real AES S-box is not linear, but it is bijective, which is the property that preserves the sum over a full byte range.

Common errors include using a non-bijective S-box, which breaks the property, and forgetting that AddRoundKey constants cancel only over an even-sized set. Production limits: this toy is educational and not a cipher. A safe environment is an offline venv.

---

## Security Impact

Integral attacks broke reduced-round versions of AES and other ciphers and demonstrated that ciphers with strong diffusion can still have exploitable deterministic properties over a limited number of rounds. Against full AES they fail because the number of rounds exceeds the longest integral distinguisher. The main impact is on cipher design: round counts and diffusion must be chosen so that no integral distinguisher covers the full cipher.

---

## Detection

Integral cryptanalysis is an offline chosen-plaintext attack with no runtime trace. Defence is design-time validation, ensuring the best integral distinguisher covers fewer rounds than the cipher uses. In a lab, a sudden request for $2^8$ plaintexts with a single varying byte is the observable pattern, but this is rarely a practical detection signal for deployed systems.

---

## Prevention and Mitigation

- Use ciphers with enough rounds that integral distinguishers cannot cover the full cipher, as AES does. See [[Advanced-Encryption-Standard]].
- Use nonlinear, bijective S-boxes and strong diffusion so that active bytes spread predictably only for a limited number of rounds. See [[Confusion-and-Diffusion]].
- Avoid exposing large chosen-plaintext oracles where possible.
- Prefer standard AEAD constructions over custom designs, because custom designs rarely receive integral analysis. See [[AEAD]].

---

## Current Relevance

Integral cryptanalysis is not a practical attack on current secure configurations. Full AES, Camellia, and other standard ciphers have round counts chosen to leave a wide margin against integral attacks. The technique remains an important tool in cryptanalysis and is used to analyze reduced-round ciphers and to evaluate new designs. It also combines with other methods, such as integral-differential attacks.

> [!important]+ Practicality statement
>
> Not practical against full-round AES or other standard ciphers. Historically broke reduced-round AES-like ciphers and shaped round-count choices. Relevant to cipher design and academic analysis, not to correctly configured deployments.

---

## Related Concepts

A chosen-plaintext attack in the [[Chosen-Plaintext-Attacks-Crypto]] model. Related to [[Differential-Cryptanalysis]] via higher-order differentials and to truncated differentials. Applied to [[Advanced-Encryption-Standard]] internals such as [[AES-MixColumns]] and [[AES-SubBytes]]. Uses finite-field and XOR properties from [[Finite-Fields]].

---

## References

- Daemen, J., Knudsen, L., and Rijmen, V. "The Block Cipher Square." *Fast Software Encryption (FSE '97)*, LNCS 1267, Springer, 1997. Accessed 2026-11-24.
- Knudsen, L. R. "Truncated and Higher Order Differentials." *Fast Software Encryption (FSE '94)*, LNCS 1008, Springer, 1995. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 197: Advanced Encryption Standard*. 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf — Accessed 2026-11-24.
- Daemen, J. and Rijmen, V. *The Design of Rijndael: AES — The Advanced Encryption Standard*. Springer-Verlag, 2002. Accessed 2026-11-24.
- Biham, E. and Shamir, A. "Differential Cryptanalysis of DES-like Cryptosystems." *Journal of Cryptology*, 4(1), 1991. Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 3. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
