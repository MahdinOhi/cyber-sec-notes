---
title: Related-Key Attacks
aliases:
  - Related-Key Cryptanalysis
  - Related-Key Attack Model
tags:
  - cryptography
  - cryptanalysis
  - block-ciphers
  - key-schedule
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Related-Key Attacks

> [!info]+ Key idea
>
> A related-key attack assumes the attacker can obtain encryptions under several different keys whose relationships are known, even though the keys themselves are secret. It targets weakness in how a cipher expands one key into round keys, the key schedule, and historically exposed serious flaws in algorithms such as AES-256 and KASUMI.

---

## Definition and Scope

In a related-key attack the attacker knows a mathematical relationship between two or more secret keys, for example $K_2 = K_1 \oplus \Delta$, but does not know $K_1$ itself. Using encryptions under both keys, the attacker tries to recover one of the keys or distinguish the cipher from random.

The attack is a model, like chosen plaintext, that exploits structure in the cipher's key schedule (the algorithm that derives round keys from the master key). A cipher whose round keys are derived poorly can show correlations that let an attacker combine information from encryptions under related keys.

> [!warning]+ Classification
>
> Related-key cryptanalysis is a mathematical attack on the algorithm and its key schedule. Whether it is a practical threat depends on whether an application ever lets an attacker obtain encryptions under chosen related keys. For most correctly configured protocols it does not, which limits real-world relevance even when the cipher has a theoretical related-key weakness.

---

## Historical Background

The model was introduced by Eli Biham in 1993 and studied systematically in the 1990s and 2000s. It initially looked like an unrealistic academic threat, but became prominent with the analysis of modern ciphers. Related-key attacks were applied to reduced-round AES, and in 2009 Alex Biryukov and Dmitry Khovratovich presented a related-key attack on the full AES-256 with a complexity around $2^{99}$, far faster than brute force ($2^{256}$) though still impractical. A related-key distinguisher for the full AES-192 and AES-256 was also published by Biryukov, Khovratovich, and Nikolic in 2009.

The attack model proved highly relevant to real ciphers with weak key schedules. KASUMI, the block cipher used in 3G mobile communications, was broken with a related-key attack (the sandwich attack) that led to practical distinguishing attacks in academic settings. These results reshaped how key schedules are designed: modern designs aim for strong diffusion between master key bits and round keys.

---

## Target Algorithms and Protocols

Related-key attacks target:

- Ciphers with simple or poorly diffusing key schedules, where a difference in the master key propagates predictably into round keys.
- AES-256 and AES-192 in reduced-round and full-round distinguishers, although the full attacks are not practical against real systems. See [[Advanced-Encryption-Standard]] and [[AES-Key-Expansion]].
- KASUMI and other legacy ciphers with weak key schedules, where attacks became practically usable.
- Protocols that let attackers influence keys, such as key exchange implementations that accept related group elements or systems that derive multiple keys with insufficient separation.

They do not threaten AES in normal use, because protocols do not expose encryption under chosen related keys.

---

## Required Conditions and Attacker Capabilities

- The attacker can obtain plaintext-ciphertext pairs under multiple keys $K$, $K \oplus \Delta_1$, $K \oplus \Delta_2$, and so on, with known differences $\Delta_i$.
- The attacker may need chosen plaintexts as well, combining related-key with CPA.
- The differences must be ones the cipher's key schedule handles in a exploitable way.
- Large data and time for full-round attacks, often beyond practical resources.

The key limitation is the oracle assumption. If a system always uses a single random key and never lets an attacker choose key relationships, the model does not apply.

---

## Mathematical and Technical Foundation

The attack studies how a key difference $\Delta K$ propagates. If the key schedule expands $K$ into round keys $K_1, \ldots, K_r$, a difference in $K$ produces differences in the round keys:

\[ \Delta K \longrightarrow (\Delta K_1, \Delta K_2, \ldots, \Delta K_r) \]

A good key schedule makes these differences spread rapidly and unpredictably. A weak one leaves exploitable patterns, such as many round-key differences being zero or equal.

Related-key differential cryptanalysis combines this with differential ideas from [[Differential-Cryptanalysis]]. The attacker chooses a plaintext difference $\Delta P$ and a key difference $\Delta K$, then studies the ciphertext difference:

\[ \Pr[\,E_{K \oplus \Delta K}(P \oplus \Delta P) \oplus E_K(P) = \Omega \,] \]

If this probability is biased for the correct $\Delta K$, it becomes a distinguisher or a key-recovery tool. Related-key differentials are harder to find than ordinary ones because both the data and key differences must satisfy the cipher's structure simultaneously.

The AES key schedule, described in [[AES-Key-Expansion]], was designed with good diffusion: a one-byte difference in the master key spreads to several bytes in later round keys after a few rounds. This is why related-key attacks on AES need hundreds of millions of pairs and remain theoretical.

---

## Attack Mechanism

- Choose a key difference $\Delta K$ whose propagation through the key schedule is favourable.
- Construct a related-key differential or integral distinguisher covering many rounds.
- Query the encryption oracles under $K$ and $K \oplus \Delta K$ with chosen plaintexts satisfying $\Delta P$.
- Filter pairs whose ciphertexts match the expected difference pattern.
- Use the surviving pairs to vote on key bits or to distinguish the cipher.
- Extend the distinguisher with additional rounds by guessing round-key bytes, recovering the master key.

---

## Step-by-Step Conceptual Demonstration

Objective: illustrate the idea of a key difference leading to a biased ciphertext difference, entirely offline and with a toy cipher.

Dependencies: Python 3.11 standard library.

The example uses a toy two-round operation where a specific key difference produces a predictable output difference with high probability. It is invented and not a real cipher.

```python
def toy_encrypt(block, key):
    # Educational toy: two XOR-and-shift rounds, not a real cipher.
    x = block ^ key
    x = ((x << 1) & 0xFF) | (x >> 7)
    return x ^ (key >> 1)

K = 0b10110010
delta_k = 0b00000001  # attacker sets a known key difference
for p in range(8):
    c0 = toy_encrypt(p, K)
    c1 = toy_encrypt(p, K ^ delta_k)
    print(p, format(c0 ^ c1, '08b'))
```

`toy_encrypt` is deliberately weak so the key difference leaves a visible pattern in the output differences. Expected output: a list of XOR differences that a real analysis would test for bias. This is illustrative and not recorded from a verified run.

Common errors include assuming the toy bias exists in real ciphers and ignoring that most protocols never provide related-key oracles. Production limits: no real system should rely on this demonstration. A safe environment is an offline venv.

---

## Security Impact

A successful related-key attack can recover the master key or forge encryptions under related keys, compromising confidentiality and integrity. Historically it revealed real weaknesses in KASUMI and theoretical weaknesses in AES-256. The practical impact on well-configured systems is small because the required oracle is rarely available, but the model is important for cipher design: a new cipher must demonstrate resistance to related-key attacks.

---

## Detection

There is no runtime trace of a mathematical related-key attack. Detection is a design-time activity: analyze the key schedule for good diffusion, ensure protocols derive independent keys with proper domain separation, and avoid exposing encryption under attacker-chosen keys. In protocols, monitor for attempts to negotiate suspicious keys or to reuse key material in related ways.

---

## Prevention and Mitigation

- Design key schedules with strong diffusion so master-key differences spread quickly, as AES does.
- Use key derivation with domain separation so that different keys used for different purposes are independent. See [[Key-Derivation-Functions]].
- Do not expose encryption oracles under attacker-influenced keys; fix keys during a session.
- Use ciphers and modes recommended by standards and avoid legacy ciphers with weak schedules such as KASUMI.
- Prefer full-round AES with standard key sizes, for which no practical related-key attack exists.

---

## Current Relevance

Related-key attacks are not practical against current secure configurations. The full AES-256 related-key attack needs about $2^{99}$ operations and $2^{99}$ data, which is theoretically below brute force but utterly infeasible in practice, and it requires a related-key oracle that standard protocols do not provide. AES-128 has no practical related-key attack. The model remains important in cipher design and for legacy ciphers like KASUMI, where related-key techniques were effectively applied.

> [!important]+ Practicality statement
>
> Not practical against AES or modern ciphers in normal use because the required related-key oracle does not exist in standard protocols. Relevant to cipher design evaluation and to legacy ciphers with weak key schedules.

---

## Related Concepts

An adversary model related to [[Chosen-Plaintext-Attacks-Crypto]] and differential techniques in [[Differential-Cryptanalysis]]. Targets key schedules such as [[AES-Key-Expansion]]. Compare with [[Integral-Cryptanalysis]] for other structural attacks.

---

## References

- Biham, E. "New Types of Cryptanalytic Attacks Using Related Keys." *Journal of Cryptology*, 7(4), 1994. Accessed 2026-11-24.
- Biryukov, A. and Khovratovich, D. "Related-Key Cryptanalysis of the Full AES-192 and AES-256." *ASIACRYPT 2009*, LNCS 5912, Springer, 2009. Accessed 2026-11-24.
- Biryukov, A., Khovratovich, D., and Nikolic, I. "Distinguisher and Related-Key Attack on the Full AES-256." *CRYPTO 2009*, LNCS 5677, Springer, 2009. Accessed 2026-11-24.
- National Institute of Standards and Technology. *FIPS 197: Advanced Encryption Standard*. 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf — Accessed 2026-11-24.
- Sugita, M., Kawaguchi, Y., and Bannier, A. "Related-Key Differential Attacks on KASUMI." *ASIACRYPT 2007*, LNCS 4833, Springer, 2007. Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 3. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
