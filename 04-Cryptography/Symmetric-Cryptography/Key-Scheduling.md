---
title: Key Scheduling
aliases:
  - Key Schedule
  - Key Expansion
tags:
  - cryptography
  - symmetric
  - design-principles
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Scheduling

> [!info]+ Key idea
>
> A key schedule (or key expansion) turns one master key into the distinct round keys used in each round of an iterated cipher. A good schedule spreads every master-key bit across all round keys and avoids simple relationships that attackers could exploit.

## What this note covers

This note explains why iterated ciphers need a key schedule, what a good schedule must achieve, and how schedules work in DES and AES. It covers round-key generation, the concepts of diffusion and non-linearity in the schedule, related-key attacks, weak keys, and implementation considerations such as on-the-fly key expansion and storage.

The note builds on [[Secret-Key-Encryption]], [[Feistel-Networks]], and [[Substitution-Permutation-Networks]], and it supports [[Data-Encryption-Standard]], [[Triple-DES]], and [[Advanced-Encryption-Standard]]. The attack class that targets schedules is [[Related-Key-Attacks]] in Module 6.

## Why a cipher needs a key schedule

An iterated cipher applies the same round structure many times, once per round. If the exact same key were used in every round, the cipher would be vulnerable: an attacker could exploit the repetition, and some rounds might cancel each other. The key schedule solves this by deriving a different round key (also called a subkey) for each round from a single master key.

The master key $K$ is the secret shared by the communicating parties. The key schedule is a deterministic algorithm $G$ that produces round keys:

\[
(K_1, K_2, \ldots, K_r) = G(K)
\]

where $r$ is the number of rounds. The schedule is public; only $K$ is secret. Because $G$ is deterministic, sender and receiver derive identical round keys from the same master key.

Using different subkeys per round has three benefits:

- It prevents the round structure from repeating in a way an attacker can exploit.
- It ensures that each round depends on the whole key, not just a subset of its bits.
- It increases the apparent complexity of the cipher without increasing the length of the secret that must be distributed.

## Requirements for a good key schedule

A well-designed key schedule should satisfy several properties.

First, it should have good diffusion. Every bit of the master key should influence many round keys, and every round key should depend on many master-key bits. If a single master-key bit affected only one round key, an attacker could attack the cipher one round at a time.

Second, it should be non-linear. If the schedule were purely linear, an attacker who learns differences between round keys could solve for the master key with linear algebra. Non-linear components such as S-boxes or rotations combined with constants break such relationships.

Third, the round keys should look independent. Ideally there should be no simple, exploitable relationship between $K_i$ and $K_j$ for $i \neq j$. In practice some relationship is unavoidable because all round keys come from one master key, but it should not be useful to an attacker.

Fourth, the schedule should be efficient. Many implementations expand the key on the fly during encryption rather than storing all round keys, especially in hardware with limited registers. The schedule should therefore generate subkeys quickly and with little state.

Fifth, there should be no weak keys. A weak key is a master key for which the schedule produces repeated or degenerate round keys, making the cipher much easier to break. DES has a small number of such keys, discussed below.

## The DES key schedule

DES uses a 56-bit master key (see [[Data-Encryption-Standard]]). Its key schedule produces sixteen 48-bit subkeys, one for each of its 16 rounds. The steps are:

1. The 56-bit key is passed through a fixed permutation called PC-1 (Permuted Choice 1), which drops every eighth bit (the parity bits) and rearranges the remaining 56 bits.
2. The 56 bits are split into two 28-bit halves, $C_0$ and $D_0$.
3. For each round $i$ from 1 to 16, both halves are rotated left by either one or two positions, according to a fixed schedule: rotations of 1, 1, 2, 2, 2, 2, 2, 2, 1, 2, 2, 2, 2, 2, 2, 1.
4. After rotation, the concatenated 56 bits pass through PC-2 (Permuted Choice 2), which selects 48 bits in a fixed order to form the round subkey $K_i$.

Because the rotations are simple permutations, the DES schedule is mostly linear. It provides good diffusion because each master-key bit appears in about 14 of the 16 subkeys, but its linearity is a design limitation. Combined with the short 56-bit key, this makes DES vulnerable to brute force, and related-key analysis is also possible.

### Weak keys in DES

Because PC-1 and the rotations are deterministic and linear, a few master keys produce identical or highly repetitive subkeys. DES has four weak keys (keys where all sixteen subkeys are identical) and six pairs of semi-weak keys (keys where the subkeys come in just two alternating values). Additionally, there are 48 possibly weak keys with only four distinct subkeys.

These keys are easy to test for and should be rejected during key generation. In practice, randomly chosen 56-bit keys almost never hit them, and the far larger problem is the key's short length. The existence of weak keys is a cautionary example of what a schedule should avoid.

## The AES key schedule

AES has a more sophisticated schedule because it must support three key sizes and produce more subkey material than DES. The details depend on the key size; see [[AES-Key-Expansion]]. The schedule operates on 32-bit words and uses the following ideas:

- For AES-128, the 16-byte key becomes 44 words, which are grouped into eleven 128-bit round keys (one initial key plus one per round).
- For AES-192 there are 52 words and thirteen round keys; for AES-256 there are 60 words and fifteen round keys.
- In each group of four new words, the first word goes through a RotWord (a byte rotation), a SubWord (applying the S-box to each byte), and an XOR with a round constant called Rcon. The other words are derived by XORing with previously generated words.

The RotWord and SubWord steps provide non-linearity, and the Rcon constants break symmetry between rounds. The XOR chain spreads each master-key byte across many words. This schedule is designed to resist related-key attacks and to have no known weak keys.

The AES schedule is invertible: given any round key, one can work backwards to recover the master key. This is expected, because the round keys contain all the information in the master key. It is why round keys must be protected with the same care as the master key.

## Weak key schedules and related-key attacks

A related-key attack (see [[Related-Key-Attacks]]) is a scenario where the attacker can obtain encryptions under several keys whose relationship is known, for example keys that differ in one bit, even though the actual key values are secret. If the key schedule has simple linear structure, such related keys produce related round keys, and the attacker can exploit the pattern to recover the master key faster than brute force.

Several real ciphers have had weaknesses in their schedules. RC4's key scheduling algorithm has well-known biases. Some early hash-based constructions and older ciphers allowed related-key attacks. Blowfish's key schedule is notably slow and has weaknesses against certain attack classes, which is one reason Twofish was designed with a more rigorous schedule.

The lesson is that the schedule is part of the cipher's security, not a minor detail. A strong round function with a weak schedule can still be broken.

## Key expansion on the fly

In hardware and constrained devices, storing all round keys may be expensive. AES-256, for example, uses fifteen 128-bit round keys, which is 240 bytes. A compact implementation can instead generate each round key just before it is needed and discard it afterwards, performing the expansion in parallel with the rounds.

This approach saves storage but has implications:

- The schedule must be fast enough not to become a bottleneck.
- Decryption needs the round keys in reverse order, so some implementations precompute all of them or run the schedule backwards.
- For very constrained devices, the energy used by repeated key expansion is a design consideration.

In software, precomputing all round keys once per key setup is usually simplest and fastest, because a single key typically encrypts many blocks. Libraries such as OpenSSL and Python's `cryptography` expand the key during cipher object creation.

## Worked example: a toy key schedule

To see diffusion in a schedule, consider a tiny educational example. Let the master key be 8 bits, $K = 10110010_2$, and generate four 4-bit round keys by rotating the key left by one bit per round and taking the low nibble. This is intentionally weak and not secure.

Master key bits: $1\,0\,1\,1\,0\,0\,1\,0$.

Round 1: rotate left by 1 gives $0\,1\,1\,0\,0\,1\,0\,1$; low nibble is $0101_2$.
Round 2: rotate left by 2 gives $1\,1\,0\,0\,1\,0\,1\,0$; low nibble is $1010_2$.
Round 3: rotate left by 3 gives $1\,0\,0\,1\,0\,1\,0\,1$; low nibble is $0101_2$.
Round 4: rotate left by 4 gives $0\,0\,1\,0\,1\,0\,1\,1$; low nibble is $1011_2$.

Round keys: $0101, 1010, 0101, 1011$. Notice that round keys 1 and 3 are identical, a direct consequence of the simple rotation and short key. A real schedule avoids such collisions. This example also shows why non-linearity matters: a rotation-only schedule is just moving bits around, so any relationship in the master key persists in the round keys.

## Implementation and side-channel notes

The key schedule processes secret material, so it can leak information through side channels. If the schedule's S-box lookups or rotations depend on secret bits in a way that affects timing or power consumption, an attacker may recover the master key. AES hardware with AES-NI avoids this by performing the entire encryption, including key expansion, in constant-time circuitry.

In software, constant-time implementations avoid data-dependent branches and table lookups in the schedule. The `cryptography` library and OpenSSL provide such implementations. Do not write a custom key schedule for production use; use a vetted library.

> [!warning]+ Round keys are secrets
>
> Round keys are derived from the master key and reveal it, so they must be stored and handled with the same protection as the master key. Leaving expanded round keys in memory, writing them to disk, or failing to wipe them can expose the key even if the original master key was handled carefully.

## Schedule design strategies

Key schedules can be built in several ways.

Permutation-based schedules, like DES's, move key bits around with fixed permutations and rotations. They are simple and fast but mostly linear, which makes related-key analysis easier and allows weak keys.

S-box-based schedules, like AES's, pass words through non-linear S-boxes and add round constants. The non-linearity and constants break the linear structure that related-key attacks need; see [[AES-Key-Expansion]].

Hash-based schedules derive round keys by hashing the master key with counter values. This gives good diffusion and is easy to analyse when the hash function is strong, but it is slower and unusual in standard block ciphers.

On-the-fly schedules generate each subkey just before use, saving storage. Precomputed schedules generate all keys at setup, which is faster per block but uses more memory.

The choice affects both security and implementation cost, and there is no single best answer for all ciphers.

## Worked second example: an AES-style word expansion

To see how non-linearity enters a schedule, consider a simplified version of AES-128's expansion. The 16-byte key is treated as four 32-bit words $W_0, W_1, W_2, W_3$. Each new word is derived from the word four positions earlier and the previous word:

\[
W_i = W_{i-4} \oplus W_{i-1} \quad \text{(simplified)}
\]

Every fourth word first goes through a RotWord (a byte rotation) and a SubWord (an S-box applied to each byte), then an XOR with a round constant called Rcon. The rotation and S-box make the relation non-linear, and the Rcon constant makes each round different. Without these, an attacker who knows one word difference could propagate it linearly through all round keys. With them, the relation is complex enough to resist practical related-key attacks. The full AES schedule is described in [[AES-Key-Expansion]].

## Common pitfalls

A purely linear schedule, which enables related-key attacks.

Failing to reject weak keys, if the cipher has any; see [[Data-Encryption-Standard]].

Generating round keys with poor randomness instead of deterministically from the master key; both sides must derive identical subkeys.

Leaving expanded round keys in memory longer than necessary; they are as secret as the master key.

Using a round constant with too little variation, allowing slide attacks where rounds are interchangeable.

## Schedule analysis and slide attacks

A weakness that is specific to iterated ciphers is the slide attack. If a key schedule makes all rounds essentially identical, an attacker can pair plaintexts whose encryptions are shifted by one round and exploit the repetition to recover the key with work independent of the number of rounds. Adding round constants or non-linear transformations that differ per round breaks the self-similarity that slide attacks need. This is one reason AES includes Rcon values in its schedule and why DES uses an irregular pattern of rotations.

Related-key attacks ([[Related-Key-Attacks]]) exploit predictable relationships between round keys. A schedule that is purely linear preserves differences: if two master keys differ in a known way, all their round keys differ in corresponding known ways, which an attacker can propagate through the cipher. Non-linear components and per-round constants destroy this propagation. AES was designed with these attacks in mind, and its schedule has no known practical related-key weakness.

When evaluating a cipher's schedule, cryptanalysts therefore ask two questions: are the rounds distinguishable from one another, and do related master keys produce unrelated round keys? A schedule that fails either question can undermine an otherwise strong round function.

## Summary

A key schedule expands one master key into the distinct round keys required by an iterated cipher. A good schedule diffuses every master-key bit across many round keys, uses non-linearity to prevent algebraic attacks, produces round keys with no exploitable relationships, and avoids weak keys. DES's schedule is mostly linear and has a few weak keys, while AES uses rotations, S-boxes, and round constants for stronger separation. Schedules can be precomputed or generated on the fly, but because they handle secret material they must be implemented in constant time. Use library key expansion rather than a custom design.

## References

- [FIPS 46-3: Data Encryption Standard](https://csrc.nist.gov/pubs/fips/46-3/final) — National Institute of Standards and Technology, 1999. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [The Design of Rijndael: AES - The Advanced Encryption Standard](https://link.springer.com/book/10.1007/978-3-662-04722-4) — Joan Daemen and Vincent Rijmen, Springer, 2002. Accessed 2026-11-24.
- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
