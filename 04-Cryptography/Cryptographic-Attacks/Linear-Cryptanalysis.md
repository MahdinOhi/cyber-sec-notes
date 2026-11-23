---
title: Linear Cryptanalysis
aliases:
  - Linear Attack
  - LAT Cryptanalysis
tags:
  - cryptography
  - cryptanalysis
  - block-ciphers
  - s-boxes
  - probability
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Linear Cryptanalysis

> [!info]+ Key idea
>
> Linear cryptanalysis finds a linear relationship between plaintext bits, ciphertext bits, and key bits that holds with a probability slightly different from one half. With enough known plaintext-ciphertext pairs, the bias reveals key bits. It is the second foundational statistical attack on block ciphers, alongside [[Differential-Cryptanalysis]].

---

## Definition and Scope

Linear cryptanalysis is a known-plaintext statistical attack. The attacker discovers an equation involving a subset of plaintext bits, a subset of ciphertext bits, and a subset of key bits that is true more often (or less often) than random guessing. Each known pair casts a vote; the majority reveals information about the key.

Where differential cryptanalysis chooses input differences, linear cryptanalysis exploits correlations that exist no matter what the plaintext is. That makes it a known-plaintext attack rather than a chosen-plaintext one, which is often more realistic. It is a mathematical attack on the algorithm, not on an implementation.

> [!warning]+ Classification
>
> Linear cryptanalysis targets the mathematics of a cipher, especially nonlinear S-boxes whose behaviour is close to linear for some bit combinations. Secure modern ciphers are designed with a wide margin against it. It broke DES in principle but does not threaten AES at full rounds.

---

## Historical Background

Linear cryptanalysis was invented by Mitsuru Matsui of Mitsubishi Electric, first presented at EUROCRYPT 1993 and later expanded in his 1994 paper "Linear Cryptanalysis Method for DES Cipher" and a full attack on DES. Matsui demonstrated that DES could be broken with about $2^{43}$ known plaintexts, faster than brute force, though the data requirement still made it impractical in most situations. He later implemented the attack and recovered a DES key, a landmark demonstration that statistical attacks work in practice given enough data.

The attack prompted a deeper understanding of S-box design. Just as differential cryptanalysis led to the differential uniformity criterion, linear cryptanalysis led to the requirement of low linear approximation probability and high nonlinearity for S-boxes. It was revealed that the DES designers had also tuned S-boxes with some awareness of linear-like correlations, again showing the value of designing against attacks.

AES (Rijndael) was selected with strong resistance to both linear and differential cryptanalysis, and its $8 \times 8$ S-box was chosen partly for its excellent nonlinearity and differential properties. See [[AES-SubBytes]].

---

## Target Algorithms and Protocols

Linear cryptanalysis targets block ciphers with nonlinear components that have exploitable linear approximations. Historically it applied to DES, FEAL, and numerous reduced-round ciphers. It needs known plaintext-ciphertext pairs, so it works in the [[Known-Plaintext-Attacks-Crypto]] model.

It does not break full AES, ChaCha20, or current standard ciphers, whose design explicitly bounds the best linear bias to negligible levels over the full number of rounds.

---

## Required Conditions and Attacker Capabilities

- A large set of known plaintext-ciphertext pairs. For DES the classic figure is about $2^{43}$ pairs.
- Knowledge of the cipher specification, per [[Kerckhoffs-Principle]].
- A high-bias linear approximation covering most of the cipher, plus a final key-guessing step.
- Computational resources to count correlations across many key guesses.

The large data requirement is the main practical barrier. The attack is cheap in computation once the data is available.

---

## Mathematical and Technical Foundation

### Linear expressions over bits

Let $X[i]$ denote bit $i$ of an $n$-bit value, indexing from a fixed convention. A linear expression is an XOR of selected bits:

\[ X[i_1] \oplus X[i_2] \oplus \cdots \oplus X[i_k] \]

Linear cryptanalysis looks for approximations of the form:

\[ P[i_1] \oplus \cdots \oplus P[i_a] \oplus C[j_1] \oplus \cdots \oplus C[j_b] = K[l_1] \oplus \cdots \oplus K[l_c] \]

where $P$ is plaintext, $C$ is ciphertext, $K$ is the key, and the equality holds with probability $p \neq 1/2$. The sets of bit positions are called masks. A mask can be represented as a bit string with 1s in the selected positions; for a mask $\Gamma$, the parity of $X$ under $\Gamma$ is:

\[ \Gamma \cdot X = \bigoplus_{i} \Gamma_i \, X_i \]

where multiplication and XOR are over $\mathbb{F}_2$ (the field with two elements). The approximation is then:

\[ \Gamma_P \cdot P \oplus \Gamma_C \cdot C = \Gamma_K \cdot K \]

### Bias and probability

If the equation holds with probability $p$, the bias is:

\[ \varepsilon = p - \frac{1}{2} \]

and the absolute bias $|\varepsilon|$ measures how far from random the relation is. If $|\varepsilon|$ is large enough, an attacker can determine $\Gamma_K \cdot K$ by majority vote: for each known pair, compute the left-hand side $\Gamma_P \cdot P \oplus \Gamma_C \cdot C$; if it is 0 more than half the time, then $\Gamma_K \cdot K = 0$, otherwise it equals 1.

The number of pairs needed is roughly proportional to $1/\varepsilon^2$, a consequence of statistical estimation. Specifically, to distinguish a bias $\varepsilon$ from zero with high confidence, the required sample size scales as:

\[ N \approx \frac{1}{\varepsilon^2} \]

up to a constant depending on the desired success probability. A bias of $2^{-20}$ therefore needs on the order of $2^{40}$ pairs, while a bias of $2^{-30}$ needs around $2^{60}$ pairs.

### The linear approximation table of an S-box

For an S-box $S: \{0,1\}^m \to \{0,1\}^n$, the linear approximation table (LAT) records, for input mask $a$ and output mask $b$, how often the masked input bits equal the masked output bits:

\[ \text{LAT}[a,b] = \#\{\, x \in \{0,1\}^m \mid a \cdot x = b \cdot S(x) \,\} - 2^{m-1} \]

The count minus $2^{m-1}$ is the imbalance. The probability that $a \cdot x \oplus b \cdot S(x) = 0$ is:

\[ \Pr[\, a\cdot x \oplus b\cdot S(x) = 0 \,] = \frac{1}{2} + \frac{\text{LAT}[a,b]}{2^{m+1}} \]

so the bias contributed by that S-box is $\text{LAT}[a,b] / 2^{m+1}$. A good S-box has small maximum absolute LAT entry, a property called high nonlinearity. The AES S-box has optimal nonlinearity for an $8 \times 8$ permutation: its maximum absolute LAT entry is 32, far below the theoretical maximum of $2^{7} = 128$ that a completely linear function would have. Under the convention used here that gives a maximum single S-box bias of $32/2^{9} = 2^{-4}$. Other texts define correlation with a different scaling, so the same S-box is sometimes quoted as having maximum correlation $2^{-2}$; the convention matters less than the fact that the largest bias is small. Because no single S-box approximation is very strong, an attacker must chain many of them across rounds, which the piling-up lemma then suppresses.

> [!note]+ Convention note
>
> LAT values and bias formulas vary in sign and scaling between textbooks. What matters for the attack is the magnitude of the probability imbalance. The formula above gives one consistent convention; always use the same convention when reproducing numbers.

### The piling-up lemma

To combine biases across rounds, linear cryptanalysis uses the piling-up lemma. If independent random binary variables $X_1, \ldots, X_n$ have biases $\varepsilon_i$ toward 0, meaning $\Pr[X_i=0] = 1/2 + \varepsilon_i$, then the bias of their XOR is:

\[ \varepsilon = 2^{\,n-1} \prod_{i=1}^{n} \varepsilon_i \]

This shows that composing several biased approximations multiplies their biases and quickly drives the overall bias toward zero. For example, if two independent approximations each have bias $1/8$, the XOR has bias $2^{1} \cdot (1/8)\cdot(1/8) = 2/64 = 1/32$. If four each have bias $1/8$, the result is $2^{3}\cdot(1/8)^4 = 8/4096 = 1/512$. This rapid decay is why ciphers with many rounds resist linear cryptanalysis: the attacker must find a trail with as few active S-boxes as possible.

The independence assumption in the piling-up lemma is an approximation — round keys and intermediate values are not truly independent — but it works well enough in practice to guide attacks, and deviations are themselves studied in refined analyses.

### Worked numerical example on a tiny S-box

Use the same invented $4 \times 4$ S-box from [[Differential-Cryptanalysis]]:

\[ S = [6,4,C,5,0,7,2,E,1,A,F,B,9,3,D,8] \]

Compute the imbalance for input mask $a=1$ (the least significant bit) and output mask $b=1$. We need to count $x$ where $(x \cdot 1) = (S(x) \cdot 1)$, that is, where the least significant bit of $x$ equals the least significant bit of $S(x)$. Listing the low bit of $S(x)$ for $x=0..15$: $S$ values 6,4,C,5,0,7,2,E,1,A,F,B,9,3,D,8 have low bits 0,0,0,1,0,1,0,0,1,0,1,1,1,1,1,0. Compare with low bit of $x$: 0,1,0,1,0,1,0,1,0,1,0,1,0,1,0,1.

Equality holds at $x = 0, 2, 3, 4, 5, 9, 11, 13$ — that is 8 out of 16. So $\Pr[\text{equality}] = 8/16 = 1/2$ and the bias is zero for this mask pair. Try $a=1, b=4$ (output bit 2, value 4). The bit-2 values of $S(x)$ are: for S values 6(1),4(1),C(1),5(1),0(0),7(1),2(0),E(1),1(0),A(0),F(1),B(0),9(0),3(0),D(1),8(0) — that is 1,1,1,1,0,1,0,1,0,0,1,0,0,0,1,0. Compare to low bit of $x$ (0,1,0,1,...). Equality count: at $x=1,3,4,5,7,8,10,14$ = 8 out of 16, again bias zero. This tiny S-box has near-perfect linear behaviour for these masks; a real secure S-box would show noticeably nonzero LAT entries for at least some mask pairs, and the attacker searches all $a,b$ to find the largest.

The lesson: the attacker exhaustively evaluates all input and output masks, ranks the approximation probabilities, and selects the strongest for building a multi-round linear trail.

> [!note]+ Toy values
>
> This $4 \times 4$ S-box is invented for hand computation and is not secure. The arithmetic demonstrates the method; real analysis uses full cipher S-boxes and large mask searches.

---

## Attack Mechanism

The full algorithm, essentially Matsui's Algorithm 2, works as follows.

- Construct the LAT for every S-box of the cipher and search for high-bias one-round linear approximations.
- Chain compatible one-round approximations into a linear trail covering $r-1$ rounds, using the piling-up lemma to estimate the overall bias, and choose the trail with the largest absolute bias.
- Derive the plaintext and ciphertext masks of the trail; the remaining key bits appear in the final round.
- For each candidate value of the last-round key bits, partially decrypt the ciphertexts, compute the linear expression, and count how often it is 0.
- The correct key value produces a count with the predicted bias; wrong values produce roughly uniform counts. Pick the strongest.
- Use the key schedule to extend recovered round-key bits to the full master key, and verify on additional pairs.

A simpler variant, Matsui's Algorithm 1, recovers one key bit directly from a one-bit linear approximation without guessing, but it needs more data.

---

## Step-by-Step Conceptual Demonstration

Objective: compute a small LAT and observe how a bias would be measured from counts, offline.

Dependencies: Python 3.11 standard library.

The example builds the linear approximation table of the invented S-box and reports the largest magnitude entry, which is the strongest single S-box approximation.

```python
S = [0x6, 0x4, 0xC, 0x5, 0x0, 0x7, 0x2, 0xE,
     0x1, 0xA, 0xF, 0xB, 0x9, 0x3, 0xD, 0x8]

def parity(v):
    return bin(v).count("1") & 1

def lat(sbox):
    table = [[0] * 16 for _ in range(16)]
    for a in range(16):
        for b in range(16):
            count = sum(1 for x in range(16)
                        if parity(a & x) == parity(b & sbox[x]))
            table[a][b] = count - 8
    return table

T = lat(S)
a_best = b_best = 0
best = 0
for a in range(1, 16):
    for b in range(16):
        if abs(T[a][b]) > best:
            best, a_best, b_best = abs(T[a][b]), a, b
print("largest |LAT| entry (nonzero input mask):", best)
print("masks:", hex(a_best), hex(b_best), "bias magnitude:", best / 32.0)
```

`parity` computes XOR of bits, `lat` builds the table per the formula, and the search finds the largest imbalance. Expected output: some integer magnitude and a corresponding bias. Values are illustrative and not recorded from a verified run; the exact maximum depends on the invented S-box.

Common errors include confusing the LAT count with probability, forgetting to subtract $2^{m-1}$, and assuming the piling-up lemma's independence holds exactly. Production limits: this toy is educational; real linear cryptanalysis uses full ciphers and enormous datasets. A safe environment is an offline venv.

---

## Security Impact

A successful linear attack recovers the key and breaks confidentiality. Against DES it was the first attack with a data requirement low enough to be taken seriously, even if still impractical for most attackers. Its broader impact was to establish nonlinearity as a formal design criterion: modern S-boxes are chosen so that the maximum LAT entry is small, which keeps the best trail bias too low to exploit.

---

## Detection

Linear cryptanalysis is offline and leaves no runtime trace. Defence is design-time: compute the maximum linear bias over the full cipher and confirm the required number of known plaintexts exceeds any feasible amount. In a lab, large volumes of known-plaintext queries are the only conceivable signal, and this is not a practical detection mechanism for real systems.

---

## Prevention and Mitigation

- Use standard ciphers whose S-boxes have high nonlinearity and low maximum LAT entries, such as AES. See [[AES-SubBytes]].
- Use enough rounds that the piling-up lemma drives the best trail bias to a negligible value.
- Use strong diffusion so that many S-boxes are active in any linear trail, multiplying many small biases. See [[Confusion-and-Diffusion]].
- Avoid exposing huge numbers of known plaintext-ciphertext pairs where possible, though modern ciphers do not rely on hiding them.
- Retire legacy ciphers with strong linear distinguishers. See [[Data-Encryption-Standard]].

---

## Current Relevance

Linear cryptanalysis is not a practical attack on current secure configurations. Full AES has no known linear attack faster than brute force, and its design margin is large. The attack remains essential for cipher design and academic analysis, and it combines with other methods (linear-differential, zero-correlation, and multidimensional attacks) to probe modern ciphers.

> [!important]+ Practicality statement
>
> Not practical against AES or modern standard ciphers. Historically the first attack on DES with a sub-brute-force data requirement and a decisive design criterion for S-boxes. Relevant to algorithm design and reduced-round cryptanalysis, not to correctly configured deployments.

---

## Related Concepts

A known-plaintext attack in the [[Known-Plaintext-Attacks-Crypto]] model. Paired with [[Differential-Cryptanalysis]] as the two pillars of statistical block-cipher analysis. Relies on probability and bias from [[Probability-Fundamentals]] and S-box design from [[AES-SubBytes]]. Compare with [[Integral-Cryptanalysis]].

---

## References

- Matsui, M. "Linear Cryptanalysis Method for DES Cipher." *EUROCRYPT '93*, LNCS 765, Springer, 1994. https://doi.org/10.1007/3-540-48285-7_33 - Accessed 2026-11-24.
- Matsui, M. "The First Experimental Cryptanalysis of the Data Encryption Standard." *CRYPTO '94*, LNCS 839, Springer, 1994. Accessed 2026-11-24.
- Biham, E. and Shamir, A. "Differential Cryptanalysis of DES-like Cryptosystems." *Journal of Cryptology*, 4(1), 1991. Accessed 2026-11-24.
- Nyberg, K. "Perfect Nonlinear S-Boxes." *EUROCRYPT '91*, LNCS 547, Springer, 1992. Accessed 2026-11-24.
- Coppersmith, D. et al. "The Data Encryption Standard (DES) and its strength against attacks." *IBM Journal of Research and Development*, 38(3), 1994. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 197: Advanced Encryption Standard*. 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf — Accessed 2026-11-24.
