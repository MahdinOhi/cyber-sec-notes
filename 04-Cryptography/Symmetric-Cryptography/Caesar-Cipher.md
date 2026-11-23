---
title: Caesar Cipher
aliases:
  - Caesar Shift
  - Shift Cipher
tags:
  - cryptography
  - classical
  - cipher
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Caesar Cipher

> [!info]+ Key idea
>
> The Caesar cipher shifts every letter of a message by a fixed number of positions in the alphabet. It is the simplest substitution cipher and is completely insecure: with only 26 possible keys, brute force recovers the plaintext instantly.

## What this note covers

This note explains the Caesar cipher, its history, its modular arithmetic, a full worked example, a Python educational implementation, and the two attacks that break it: brute-force key search and frequency analysis. It explains precisely why the cipher is insecure and demonstrates the weakness step by step.

The note is part of the classical section of this module; see [[Classical-Cryptography]]. It builds toward [[Monoalphabetic-Substitution-Cipher]] and [[Vigenere-Cipher]], and it uses the mathematics of [[Modular-Arithmetic]] and the attack ideas in [[Brute-Force-Attacks-Crypto]] and [[Frequency-Analysis]].

## History

The Caesar cipher is named after Julius Caesar, who reportedly used a shift of three to encrypt military messages, as described by the Roman historian Suetonius. It is one of the oldest recorded substitution ciphers and was a reasonable choice in a world where most opponents could not read at all, let alone analyse letter patterns.

Today the cipher has no security value. It survives as a teaching tool because every important idea about modular arithmetic, keyspaces, and attacks can be demonstrated with it in a few lines.

## How it works

The Caesar cipher replaces each letter with the letter a fixed number of positions later in the alphabet. The shift amount is the key. To wrap around from Z back to A, the cipher uses modular arithmetic ([[Modular-Arithmetic]]) with modulus 26, the number of letters in the English alphabet.

First assign each letter a number: A = 0, B = 1, ..., Z = 25. If $P$ is the numeric value of a plaintext letter and $K$ is the shift key (an integer from 0 to 25), encryption is:

\[
C = (P + K) \bmod 26
\]

Decryption subtracts the shift:

\[
P = (C - K) \bmod 26
\]

The modulo operation gives the remainder after division, so a value above 25 wraps around. For example, $(25 + 3) \bmod 26 = 28 \bmod 26 = 2$, which is the letter C. This is why a shift of 3 maps Z to C.

> [!note]+ Key space
>
> The key $K$ can take 26 values (0 through 25). A shift of 0 leaves the message unchanged and is normally excluded in practice, leaving 25 useful keys. This tiny keyspace is the cipher's fatal weakness.

## Worked example

Encrypt the message "ATTACK AT DAWN" with a Caesar shift of 3 (the classic Caesar shift). Spaces are left unchanged.

Letter-by-letter transformation:

| Plain letter | Value $P$ | $(P+3)\bmod 26$ | Cipher letter |
|---|---|---|---|
| A | 0 | 3 | D |
| T | 19 | 22 | W |
| T | 19 | 22 | W |
| A | 0 | 3 | D |
| C | 2 | 5 | F |
| K | 10 | 13 | N |
| A | 0 | 3 | D |
| T | 19 | 22 | W |
| D | 3 | 6 | G |
| A | 0 | 3 | D |
| W | 22 | 25 | Z |
| N | 13 | 16 | Q |

The ciphertext is "DWWDFN DW GDZQ". To decrypt, subtract 3 from each letter value: D (3) minus 3 gives 0, A; W (22) minus 3 gives 19, T; and so on, recovering "ATTACK AT DAWN".

Notice that the pattern of word lengths and repeated letters is preserved. The word "ATTACK" contains two T's in a row, which become "WW" in the ciphertext. The word "DAWN" becomes "GDZQ". These patterns are clues that attackers exploit.

## Python educational implementation

The following program implements Caesar encryption and decryption and demonstrates both attacks. It is educational only and must never be used to protect real information.

```python
"""Educational Caesar cipher with brute-force and frequency attacks."""

ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"

def shift_text(text: str, key: int) -> str:
    """Shift each alphabetic character by key modulo 26."""
    out = []
    for ch in text.upper():
        if ch in ALPHABET:
            p = ALPHABET.index(ch)
            c = (p + key) % 26
            out.append(ALPHABET[c])
        else:
            out.append(ch)
    return "".join(out)

def encrypt(plaintext: str, key: int) -> str:
    return shift_text(plaintext, key)

def decrypt(ciphertext: str, key: int) -> str:
    return shift_text(ciphertext, -key)

# Worked example
ciphertext = encrypt("ATTACK AT DAWN", 3)
print("Ciphertext:", ciphertext)          # DWWDFN DW GDZQ
print("Recovered :", decrypt(ciphertext, 3))  # ATTACK AT DAWN

# Attack 1: brute force over the 26 possible keys
print("\nBrute-force candidates:")
for k in range(26):
    print(f"{k:2d}: {decrypt(ciphertext, k)}")

# Attack 2: score by English letter frequencies
FREQ = {
    "A": 8.2, "B": 1.5, "C": 2.8, "D": 4.3, "E": 12.7,
    "F": 2.2, "G": 2.0, "H": 6.1, "I": 7.0, "J": 0.15,
    "K": 0.77, "L": 4.0, "M": 2.4, "N": 6.7, "O": 7.5,
    "P": 1.9, "Q": 0.095, "R": 6.0, "S": 6.3, "T": 9.1,
    "U": 2.8, "V": 0.98, "W": 2.4, "X": 0.15, "Y": 2.0,
    "Z": 0.074,
}

def score(text: str) -> float:
    letters = [ch for ch in text if ch in ALPHABET]
    if not letters:
        return 0.0
    counts = {ch: letters.count(ch) for ch in ALPHABET}
    return sum(counts[ch] * FREQ[ch] for ch in ALPHABET) / len(letters)

best = max(range(26), key=lambda k: score(decrypt(ciphertext, k)))
print("\nBest key by frequency score:", best)
print("Candidate plaintext:", decrypt(ciphertext, best))
```

To run it, save as `caesar.py` and execute `python caesar.py` with Python 3.11 or later. No packages are needed. The first lines show the worked example. The brute-force loop prints all 26 shifted candidates, one of which is clearly the readable plaintext. The frequency scorer ranks candidates by how closely their letter distribution matches typical English; for a short message like this the score may be noisy, but for a long ciphertext it reliably picks the correct key.

The code was reasoned through and the letter arithmetic was checked by hand, but it was not executed in the writing environment, so treat the printed output as illustrative.

## Why the Caesar cipher is insecure

The cipher fails for two independent reasons, and demonstrating both teaches the two main classes of attack on classical ciphers.

### Attack 1: brute-force key search

The keyspace has only 26 elements. An attacker simply tries every shift and looks for readable text. Even by hand this takes seconds; in code it is instantaneous. The brute-force loop above demonstrates the entire attack. Any cipher whose keyspace can be searched exhaustively in reasonable time is insecure against this attack, which is why modern ciphers use keys of at least 128 bits ([[Keys-and-Keyspaces]], [[Brute-Force-Attacks-Crypto]]).

### Attack 2: frequency analysis

Even without trying all keys, the cipher leaks statistical structure. In English, the letter E appears about 12.7 percent of the time, T about 9.1 percent, and A about 8.2 percent (see [[Frequency-Analysis]]). Because a Caesar cipher is a simple shift, the relative frequencies are unchanged: the most common ciphertext letter is simply the encoding of E.

If the most frequent ciphertext letter is H and E is the most common English letter, the shift is likely $H - E = 7 - 4 = 3$. The attacker deduces the key directly from statistics. Longer messages make the estimate more reliable. This is a ciphertext-only attack: the attacker needs nothing but the intercepted text.

The deeper problem is the lack of diffusion and confusion ([[Confusion-and-Diffusion]]). Each letter is transformed independently, so the statistical fingerprint of the language passes straight through. Modern ciphers avoid this by spreading each plaintext character across many ciphertext bits.

### Attack 3: known plaintext

If an attacker knows even one plaintext letter and its ciphertext counterpart, the key follows immediately: $K = (C - P) \bmod 26$. This is the weakest possible attack model ([[Known-Plaintext-Attacks]]) and the cipher does not survive it.

## Variants

- The ROT13 cipher is a Caesar shift of 13. Because shifting twice by 13 returns to the original (since $13 + 13 = 26 \equiv 0$), the same operation encrypts and decrypts. It is used on the internet to obscure joke punchlines and spoilers, not for security.
- An affine cipher uses $C = (aP + b) \bmod 26$ with a key $(a, b)$, where $a$ must be coprime to 26. It has 312 possible keys for the alphabet, still trivially breakable, and is vulnerable to known-plaintext attack by solving two linear equations.
- The Vigenere cipher uses a sequence of Caesar shifts selected by a keyword, increasing the keyspace and defeating simple frequency analysis; see [[Vigenere-Cipher]].

## Connection to modern ciphers

The Caesar cipher is a monoalphabetic substitution with a shift structure. Its failure motivates the design principles that follow in this module:

- a large keyspace, to defeat brute force;
- non-linear substitution, to defeat algebraic attacks ([[Substitution-and-Permutation]]);
- diffusion, so that letter frequencies do not survive ([[Confusion-and-Diffusion]]);
- a key schedule when many rounds are used ([[Key-Scheduling]]).

AES embodies all of these; the Caesar cipher embodies none.

## The affine generalization

The Caesar cipher is a special case of the affine cipher, which uses the encryption rule

\[
C = (aP + b) \bmod 26
\]

where $a$ and $b$ form the key. For the cipher to be reversible, $a$ must have a multiplicative inverse modulo 26, which requires $\gcd(a, 26) = 1$, so $a$ must be odd and not divisible by 13. There are 12 valid choices of $a$ and 26 of $b$, giving 312 possible keys. Decryption uses

\[
P = a^{-1}(C - b) \bmod 26
\]

where $a^{-1}$ is the modular inverse of $a$ modulo 26; see [[Multiplicative-Inverses]] and [[Extended-Euclidean-Algorithm]].

The affine cipher is still trivially breakable. With a known plaintext pair $(P_1, C_1)$ and $(P_2, C_2)$, the attacker solves two linear equations for $a$ and $b$. Even without known plaintext, frequency analysis works because the transformation preserves the relative structure of letter frequencies. The affine cipher is worth studying because it shows that multiplying the key space by a factor of twelve changes nothing fundamental.

## A detailed frequency-analysis walkthrough

Suppose an attacker intercepts a long Caesar ciphertext and finds that the most frequent ciphertext letter is H, followed by K and then B. Using the English frequency table, they guess that H encodes E, K encodes T, and B encodes A.

From H encoding E: the shift is $H - E = 7 - 4 = 3$. So the key is assumed to be 3.

The attacker decrypts a few words and finds readable text, confirming the guess. If the result were nonsense, they would try the next most frequent letter as the encoding of E and repeat. Because there are only 26 shifts, this process is essentially instantaneous, and it does not require trying every key explicitly: the statistics point directly to the answer.

For very short messages, the most frequent letter may not be E, so the attacker tries the top few candidates and checks which produces readable words. The redundancy of English makes the correct shift obvious even with a few dozen characters.

## Variants and historical uses

The Caesar cipher has appeared in many forms. ROT13 is a shift of 13 that is its own inverse, used online to hide spoilers. Several ancient sources describe shift ciphers, and the method remained in use for centuries because it required no equipment and its users rarely faced literate opponents with cryptanalytic training.

The Caesar box and other classical puzzles sometimes use the name, but they are transposition devices rather than shifts; see [[Transposition-Ciphers]].

In modern software, a Caesar-like shift appears in obfuscation routines and in simple toy examples, but never in a real security product. Its only legitimate uses are teaching and puzzles.

## Common mistakes

Using a shift of 0, which leaves the message unchanged.

Assuming that changing the alphabet order or using a keyword alphabet makes the cipher secure; it does not, because the key space stays tiny.

Confusing the Caesar cipher with the Vigenere cipher; the latter uses a shifting key sequence and is a different construction; see [[Vigenere-Cipher]].

Believing that removing spaces and punctuation helps; it changes nothing about the 26-key space.

Using the cipher for anything beyond a classroom demonstration.

## A second worked example and the entropy view

Encrypt "HELLO WORLD" with a shift of 17. Using $C = (P + 17) \bmod 26$:

- H (7) → 24 → Y
- E (4) → 21 → V
- L (11) → 28 mod 26 = 2 → C
- L (11) → 2 → C
- O (14) → 31 mod 26 = 5 → F
- W (22) → 39 mod 26 = 13 → N
- O (14) → 5 → F
- R (17) → 34 mod 26 = 8 → I
- L (11) → 2 → C
- D (3) → 20 → U

The ciphertext is "YVCCF NFICU". Decryption subtracts 17: Y (24) − 17 = 7, H; and so on.

From an information-theoretic view, the key has only $\log_2 26 \approx 4.7$ bits of entropy ([[Entropy]]) if chosen uniformly. A secure cipher needs a key of at least 128 bits for computational security. The gap is enormous, and it explains why brute force is instantaneous. Even if the attacker does not try all keys, the ciphertext retains almost all of the plaintext's statistical structure, so the unconditional security is also zero: the ciphertext distribution depends strongly on the plaintext distribution. See [[Information-Theoretic-Security]].

## Why the Caesar cipher remains in teaching

Despite offering no security, the Caesar cipher is a useful first example for three reasons. Its arithmetic is simple enough to perform by hand, so a beginner can verify every step without a computer. Its key space is small enough to enumerate completely, making brute force visible rather than abstract. And its failure modes, pattern preservation and frequency leakage, are the same ones that affect far more complex classical ciphers.

Students who understand why a shift of three leaks the double T in ATTACK are prepared to understand why a monoalphabetic substitution leaks letter frequencies, why a Vigenere cipher leaks key length, and why modern ciphers must provide both confusion and diffusion. The cipher is a stepping stone, not a recommendation; see [[Classical-Cryptography]].

## Summary

The Caesar cipher shifts each letter by a fixed key modulo 26. Encryption is $C = (P+K)\bmod 26$ and decryption is $P = (C-K)\bmod 26$, with a worked example turning "ATTACK AT DAWN" into "DWWDFN DW GDZQ" for key 3. The cipher is completely insecure: its 26-key space is brute-forced instantly, English letter frequencies reveal the shift in a ciphertext-only attack, and one known plaintext letter gives the key directly. It is included only as a teaching tool and must never be used for real confidentiality.

## References

- [Cryptography and Network Security: Principles and Practice](https://www.pearson.com/en-us/subject-catalog/p/cryptography-and-network-security-principles-and-practice/P200000003364) — William Stallings, Pearson, 8th edition, 2022. Accessed 2026-11-24.
- [The Code Book](https://www.simonsingh.net/The_Black_Chamber/) — Simon Singh, Anchor, 1999. Accessed 2026-11-24.
- [Communication Theory of Secrecy Systems](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf) — Claude E. Shannon, Bell System Technical Journal, 1949. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
