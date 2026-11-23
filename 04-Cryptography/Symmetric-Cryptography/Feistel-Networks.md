---
title: Feistel Networks
aliases:
  - Feistel Cipher
  - Feistel Network Structure
tags:
  - cryptography
  - symmetric
  - design-principles
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Feistel Networks

> [!info]+ Key idea
>
> A Feistel network is a symmetric round structure that splits the block in half, transforms one half with a round function and XORs the result into the other, then swaps the halves. Its defining advantage is that the round function need not be invertible, so encryption and decryption use almost identical code.

## What this note covers

This note explains the Feistel network construction in detail: how one round works, how multiple rounds compose into a full cipher, why decryption is the reverse of encryption, and the roles of the round function and key schedule. It covers balanced and unbalanced variants, works through a small numerical example, and explains how DES instantiates the structure. It also discusses the security properties and design trade-offs.

The note builds on [[Substitution-and-Permutation]] and [[Confusion-and-Diffusion]], and it leads directly into [[Data-Encryption-Standard]] and [[Triple-DES]]. It contrasts with [[Substitution-Permutation-Networks]].

## Origin and idea

The Feistel network is named after Horst Feistel, a German-American cryptographer who worked at IBM and led the design of the Lucifer cipher in the early 1970s. Lucifer was the direct predecessor of the Data Encryption Standard, so the Feistel structure is historically the most influential design for modern block ciphers.

The core insight is a clever trick. To build a reversible (invertible) cipher, one normally needs every component to be invertible. Feistel realised that a cipher can be invertible even if its round function is not. This gives the designer enormous freedom, because the round function can include arbitrary non-linear operations such as S-boxes without needing an inverse.

## One round of a Feistel network

A Feistel cipher operates on a block of $2n$ bits, split into two halves of $n$ bits each, written as $L$ (left) and $R$ (right). One round, numbered $i$, performs:

\[
L_i = R_{i-1}
\]
\[
R_i = L_{i-1} \oplus f(R_{i-1}, K_i)
\]

Here $f$ is the round function, $K_i$ is the round key for round $i$, and $\oplus$ is bitwise XOR. The round function takes the right half and the round key and produces an $n$-bit output, which is XORed with the left half. The two halves are then effectively swapped because the new left half is the old right half.

The diagram below shows a single round and then several rounds chained. Every label is quoted and no semicolons appear inside diagram text.

```mermaid
flowchart LR
    L0["Left half L i-1"] --> XOR["XOR combiner"]
    R0["Right half R i-1"] --> F["Round function f"]
    K["Round key K i"] --> F
    F --> XOR
    XOR --> R1["New right half R i"]
    R0 --> L1["New left half L i"]
```

In this diagram the old right half travels two ways: it becomes the new left half directly, and it also enters the round function. The round function output is XORed with the old left half to become the new right half. The round key enters only the round function.

Chaining rounds means feeding the output of one round into the next, with a different round key each time.

```mermaid
flowchart TD
    START["Plaintext block split into L0 and R0"] --> R1["Round 1 with key K1"]
    R1 --> R2["Round 2 with key K2"]
    R2 --> RDOTS["More rounds"]
    RDOTS --> RN["Round r with key Kr"]
    RN --> SWAP["Final swap of halves"]
    SWAP --> CIPHER["Ciphertext block"]
```

The final swap is a convention that makes the last round look like the earlier ones. Some descriptions omit it; what matters is that both encryption and decryption use the same convention. After the last round, the two halves are concatenated to form the ciphertext.

## Why decryption is the same operation

The remarkable property of a Feistel network is that decryption runs the same round structure with the round keys in reverse order. To see why, consider the round equations again:

\[
L_i = R_{i-1}, \qquad R_i = L_{i-1} \oplus f(R_{i-1}, K_i)
\]

From $L_i = R_{i-1}$ we recover the old right half immediately: $R_{i-1} = L_i$. Substituting into the second equation gives the old left half:

\[
L_{i-1} = R_i \oplus f(R_{i-1}, K_i) = R_i \oplus f(L_i, K_i)
\]

So given the round output $(L_i, R_i)$ and the same round key $K_i$, we can reconstruct the round input $(L_{i-1}, R_{i-1})$ using the same function $f$ and an XOR. No inverse of $f$ is needed. Running the rounds from $r$ down to 1 with keys $K_r, K_{r-1}, \ldots, K_1$ recovers the plaintext.

This is the practical benefit: a single implementation of the round function serves both encryption and decryption, which reduces code size and the chance of bugs. DES exploits this fully; see [[Data-Encryption-Standard]].

## Worked numerical example

Use a tiny educational Feistel network with 4-bit halves (an 8-bit block) and a simple round function $f(R, K) = (R + K) \bmod 16$ applied to the 4-bit right half. Let the plaintext be $L_0 = 3$, $R_0 = 5$ (in decimal), and use two round keys $K_1 = 2$, $K_2 = 6$.

Round 1:
- $L_1 = R_0 = 5$
- $f(R_0, K_1) = (5 + 2) \bmod 16 = 7$
- $R_1 = L_0 \oplus f = 3 \oplus 7 = 4$ (since $0011 \oplus 0111 = 0100$)

After round 1: $(L_1, R_1) = (5, 4)$.

Round 2:
- $L_2 = R_1 = 4$
- $f(R_1, K_2) = (4 + 6) \bmod 16 = 10$
- $R_2 = L_1 \oplus f = 5 \oplus 10 = 15$ (since $0101 \oplus 1010 = 1111$)

After round 2: $(L_2, R_2) = (4, 15)$. After a final swap, the ciphertext halves are $(15, 4)$.

Decryption, starting from ciphertext halves $(15, 4)$ and applying keys in reverse order:

Reverse round 2 with $K_2 = 6$:
- New right half (old $R_1$) $= L_2 = 4$
- Old left half $L_1 = R_2 \oplus f(L_2, K_2) = 15 \oplus f(4, 6) = 15 \oplus 10 = 5$

Reverse round 1 with $K_1 = 2$:
- Old right half $R_0 = L_1 = 5$
- Old left half $L_0 = R_1 \oplus f(L_1, K_1) = 4 \oplus f(5, 2) = 4 \oplus 7 = 3$

We recover $L_0 = 3$, $R_0 = 5$, the original plaintext. This confirms the reverse-key decryption property. The round function here is intentionally trivial; a real one is non-linear and complex.

## The round function

The security of a Feistel cipher rests on the round function $f$. It should have the properties discussed in [[Confusion-and-Diffusion]]:

- Non-linearity, to provide confusion. This is achieved with S-boxes (see [[Substitution-and-Permutation]]).
- Good diffusion, so each bit of the right half influences several bits of the output. DES's $f$ function expands the 32-bit right half to 48 bits, XORs with the subkey, passes through eight S-boxes, and then permutes the result. See [[Data-Encryption-Standard]].
- Dependence on the round key, so different keys give different transformations.

Because $f$ need not be invertible, the designer can use any mixture of substitutions, permutations, XORs, additions, and rotations. This freedom is the Feistel network's main attraction.

The number of rounds matters. Too few rounds leave the cipher vulnerable to differential or linear cryptanalysis; too many make it slow. DES uses 16 rounds. The design criterion is usually that known attacks require more work than exhaustive key search.

## Balanced and unbalanced variants

The classic Feistel network splits the block into two equal halves, which is called a balanced Feistel network. DES is balanced with two 32-bit halves.

An unbalanced Feistel network splits the block into unequal parts. Variants include:

- Alternating Feistel networks, where the split sizes alternate between rounds.
- Type-1, type-2, and type-3 Feistel networks, classified by how the round function's input and output sizes relate to the half sizes (see the work of Schneier and Kelsey).
- Format-preserving encryption constructions, which use unbalanced Feistel networks to encrypt values while preserving their format, such as encrypting a 16-digit credit card number into another 16-digit number. NIST standardises such constructions in SP 800-38G.

These variants are useful when the natural block size does not divide evenly into two halves, or when a specific output format is needed.

## Security considerations

A Feistel network's security depends on several factors:

- Round function strength. A weak $f$ makes the cipher vulnerable no matter how many rounds are used.
- Number of rounds. Each round adds diffusion and confusion; too few leave exploitable patterns. Reduced-round DES is vulnerable to cryptanalysis, which is how researchers studied its design.
- Key schedule quality. The round keys must be derived so that they are distinct and not trivially related. A poor key schedule enables related-key attacks. See [[Key-Scheduling]].
- Block size. A Feistel cipher inherits the limitations of its block size. DES's 64-bit block is now a weakness for high-volume encryption.
- Key size. The Feistel structure does not fix a small key. DES's 56-bit key is breakable by brute force regardless of the elegance of its structure.

The Luby-Rackoff theorem provides a theoretical foundation: with a cryptographically strong pseudorandom round function and enough rounds (three for pseudorandom permutations, four for strong pseudorandom permutations, under certain conditions), a Feistel network is provably a secure pseudorandom permutation. This result connects the practical construction to the formal notion discussed in [[Computational-Security]].

## Feistel networks versus substitution-permutation networks

| Property | Feistel network | Substitution-permutation network |
|---|---|---|
| Block handling | Splits into halves, transforms one half per round | Transforms the whole block each round |
| Round function invertibility | Not required | Required |
| Encryption and decryption code | Almost identical, reverse key order | Separate inverse operations needed |
| Diffusion per round | Slower, needs more rounds | Faster, spreads across whole block |
| Notable examples | DES, Blowfish, Twofish, Camellia | AES, Serpent |
| S-box reuse | Same S-boxes used for encryption and decryption | Inverse S-boxes needed for decryption |

Both structures can produce secure ciphers. The choice is an engineering trade-off. Feistel networks save implementation effort and area, which matters in hardware and constrained devices. SPNs can diffuse faster and may need fewer rounds. AES uses an SPN; DES uses a Feistel network.

## Variants and modern uses

The basic Feistel construction has many variants.

An unbalanced Feistel network uses halves of different sizes. This is useful when the block size is not evenly divisible, or when implementing format-preserving encryption, which encrypts values while preserving their structure, such as turning a 16-digit number into another 16-digit number. NIST SP 800-38G standardises such methods.

Alternating Feistel networks change the split sizes between rounds. Type-1, type-2, and type-3 Feistel networks, classified by Schneier and Kelsey, differ in how the round function's input and output sizes relate to the halves. These generalisations allow designers to build ciphers with unusual block sizes.

Several important ciphers use the Feistel structure. DES ([[Data-Encryption-Standard]]) is the classic balanced example. Blowfish and Twofish use Feistel networks with key-dependent S-boxes; see [[Blowfish]] and [[Twofish]]. Camellia, a cipher standardised internationally and supported in some protocols, also uses a Feistel structure. The wide use of the structure is a testament to its implementation simplicity.

## Theoretical foundation: the Luby-Rackoff theorem

The Luby-Rackoff theorem gives a formal justification for the Feistel construction. It states that if the round function is a cryptographically secure pseudorandom function, then a Feistel network with three rounds is a pseudorandom permutation, and with four rounds it is a strong pseudorandom permutation, under the relevant definitions. A strong pseudorandom permutation is secure even when the attacker can query the inverse direction.

This result matters because it reduces the problem of building a secure block cipher to the easier problem of building a secure pseudorandom function. It also confirms that the number of rounds must be sufficient: three rounds are enough for one notion but not the stronger one. Real ciphers use far more rounds because practical round functions are not ideal pseudorandom functions and because designers want a security margin.

The theorem is discussed further in [[Computational-Security]], and the attack notions are in [[Chosen-Plaintext-Attacks]] and [[Chosen-Ciphertext-Attacks]].

## Common pitfalls

Using too few rounds, which leaves partial diffusion that attackers exploit.

A round function that is too simple or linear, which fails to provide confusion.

A poor key schedule that produces related subkeys; see [[Key-Scheduling]].

Forgetting the final swap, which does not break security if done consistently but causes interoperability failures.

Assuming that the Feistel structure fixes a short key. DES is the counterexample: an elegant structure with a breakable 56-bit key.

## A second worked trace over three rounds

Use a 6-bit block split into two 3-bit halves, with the toy round function $f(R, K) = (R + K) \bmod 8$. Let the plaintext be $L_0 = 2$, $R_0 = 5$, and the round keys $K_1 = 1$, $K_2 = 3$, $K_3 = 6$. All values are small enough to check mentally.

Round 1: $L_1 = R_0 = 5$. $f = (5 + 1) \bmod 8 = 6$. In binary, $L_0 = 010$ and $f = 110$, so $R_1 = 010 \oplus 110 = 100_2 = 4$.

Round 2: $L_2 = R_1 = 4$. $f = (4 + 3) \bmod 8 = 7$. $L_1 = 101$, $f = 111$, so $R_2 = 101 \oplus 111 = 010_2 = 2$.

Round 3: $L_3 = R_2 = 2$. $f = (2 + 6) \bmod 8 = 0$. $L_2 = 100$, $f = 000$, so $R_3 = 100 \oplus 000 = 4$.

The ciphertext halves are $(2, 4)$. Decryption starts from these halves and applies keys $K_3, K_2, K_1$ in reverse. Reverse round 3: the old right half is $L_3 = 2$, and the old left half is $R_3 \oplus f(L_3, K_3) = 4 \oplus 0 = 4$. Reverse round 2: old right half is $4$, old left half is $2 \oplus f(4, 3) = 2 \oplus 7 = 5$. Reverse round 1: old right half is $5$, old left half is $4 \oplus f(5, 1) = 4 \oplus 6 = 2$. The plaintext $(2, 5)$ is recovered. Every step uses the same round function, confirming the structural advantage.

## Summary

A Feistel network splits a block into two halves and, in each round, XORs the left half with the output of a non-linear round function applied to the right half and a round key, then swaps the halves. Its defining property is that the round function need not be invertible, so decryption reuses the same structure with the round keys in reverse order. Security comes from a strong non-linear round function, enough rounds, a good key schedule, and adequate block and key sizes. DES is the most famous Feistel cipher, and the Luby-Rackoff theorem gives a formal security foundation. The alternative structure, the substitution-permutation network, is used by AES.

## References

- [FIPS 46-3: Data Encryption Standard](https://csrc.nist.gov/pubs/fips/46-3/final) — National Institute of Standards and Technology, 1999. Accessed 2026-11-24.
- [How to Construct Pseudorandom Permutations from Pseudorandom Functions](https://doi.org/10.1137/0218012) — Michael Luby and Charles Rackoff, SIAM Journal on Computing, 1988. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38G: Recommendation for Block Cipher Modes of Operation - Methods for Format-Preserving Encryption](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38G.pdf) — National Institute of Standards and Technology, 2016. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
