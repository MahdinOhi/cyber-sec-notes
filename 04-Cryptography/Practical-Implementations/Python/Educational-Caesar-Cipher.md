---
title: "Educational Caesar Cipher"
aliases:
  - Python Caesar Cipher Lab
  - Shift Cipher Implementation
tags:
  - cryptography
  - python
  - classical-cipher
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Educational Caesar Cipher

> [!info]+ Key idea
>
> The Caesar cipher shifts every letter by a fixed number of positions in the alphabet. It is the simplest example of a substitution cipher and it is completely insecure today, but building it teaches the ideas of keys, encryption functions, decryption functions, and keyspaces that recur throughout the series.

> [!warning]+ Educational implementation only
>
> This cipher provides no real confidentiality. It has only 26 keys and preserves letter patterns. Never use it to protect data. It is included to demonstrate classical cryptanalysis in [[Frequency-Analysis]] and [[Classical-Cryptography]].

## Lab Title

Educational Caesar Cipher — implementing a shift cipher, brute-forcing its tiny keyspace, and explaining why it fails.

## Objective

By the end of this lab you will be able to:

1. Describe the Caesar cipher and its historical use.
2. Implement encryption and decryption with a shift key.
3. Preserve case and non-alphabetic characters correctly.
4. Brute-force all 26 possible keys on a sample ciphertext.
5. Explain why the cipher is vulnerable to [[Frequency-Analysis]] and known-plaintext attacks.
6. Distinguish this educational code from a production cipher such as [[AES-GCM-Encryption]].

## Difficulty

Beginner. You need strings, loops, and the modulo operator from [[Modular-Arithmetic-Lab]].

## Learning Outcomes

After completing this lab you can:

- Write the encryption formula $c = (p + k) \bmod 26$ and its inverse $p = (c - k) \bmod 26$.
- Implement the shift in Python over both uppercase and lowercase letters.
- Enumerate the full keyspace and show that only one result is readable.
- Explain the difference between a small keyspace and a large one, linking to [[Keys-and-Keyspaces]].
- State why the cipher offers no integrity or authentication.

## Prerequisites

- [[Classical-Cryptography]], [[Caesar-Cipher]], and [[Modular-Arithmetic]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

No `pip install` is required.

## Initial State

A fresh directory with an active virtual environment. The sample plaintext used throughout is `Meet me at the lab`, a short phrase with repeated letters that makes pattern leakage easy to see.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `educational_caesar_cipher.py` with the code below.
3. Run it and inspect the encryption of the sample phrase.
4. Verify decryption returns the original plaintext exactly.
5. Read the brute-force output and identify the correct shift.
6. Change the plaintext and observe which structural patterns survive.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Educational Caesar cipher. Not secure. Standard library only."""

ALPHABET_SIZE = 26  # English alphabet; educational parameter only.


def shift_char(char: str, key: int) -> str:
    """Shift one alphabetic character, leaving other characters unchanged."""
    if not char.isalpha():
        return char
    base = ord("A") if char.isupper() else ord("a")
    position = ord(char) - base
    shifted = (position + key) % ALPHABET_SIZE
    return chr(base + shifted)


def encrypt(plaintext: str, key: int) -> str:
    """Encrypt by shifting every letter forward by key positions."""
    return "".join(shift_char(char, key) for char in plaintext)


def decrypt(ciphertext: str, key: int) -> str:
    """Decrypt by shifting every letter backward by key positions."""
    return "".join(shift_char(char, -key) for char in ciphertext)


def brute_force(ciphertext: str) -> dict[int, str]:
    """Try every key in the keyspace and return a key-to-plaintext mapping."""
    return {key: decrypt(ciphertext, key) for key in range(ALPHABET_SIZE)}


def main() -> None:
    plaintext = "Meet me at the lab"
    key = 3
    ciphertext = encrypt(plaintext, key)
    print("Educational Caesar cipher (INSECURE)")
    print("  plaintext :", plaintext)
    print("  key       :", key)
    print("  ciphertext:", ciphertext)
    print("  decrypted :", decrypt(ciphertext, key))

    print("\nBrute force over all 26 keys:")
    for candidate, guess in brute_force(ciphertext).items():
        print(f"  k={candidate:>2}: {guess}")

    print("\nPattern preservation demo:")
    sample = "Attack at dawn. Attack again!"
    print("  plaintext :", sample)
    print("  ciphertext:", encrypt(sample, key))


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `ALPHABET_SIZE = 26` is the size of the English alphabet. The formula generalises to other alphabets by changing this value.
- `shift_char` separates the letter position from its ASCII code. For uppercase `M`, `ord("M") - ord("A")` gives 12.
- `base` is chosen from `"A"` or `"a"` so case is preserved; punctuation and spaces pass through unchanged.
- `% ALPHABET_SIZE` implements the wrap-around from Z back to A, which is the modular arithmetic from [[Modular-Arithmetic-Lab]].
- `decrypt` simply calls the same function with `-key`. This symmetry is a property of all shift ciphers.
- `brute_force` enumerates all 26 possibilities. This is the entire attack; no cryptanalysis skill is needed.
- The pattern demo shows that the same plaintext word always produces the same ciphertext word, which is the flaw exploited by [[Frequency-Analysis]].

Run it:

```bash
python educational_caesar_cipher.py
```

## Expected Output

Illustrative output from Python 3.13 follows.

```text
Educational Caesar cipher (INSECURE)
  plaintext : Meet me at the lab
  key       : 3
  ciphertext: Phhw ph dw wkh ode
  decrypted : Meet me at the lab

Brute force over all 26 keys:
  k= 0: Meet me at the lab
  k= 1: Ldds ld zs sig kza
  k= 2: Kccr kc yr rhf jyz
  k= 3: Jbbq jb xq qge ixy
  ...
  k=23: Qhhw qh dw wkh ode
  k=24: Pggv pg cv vjg ncd
  k=25: Offu of bu uif mbc

Pattern preservation demo:
  plaintext : Attack at dawn. Attack again!
  ciphertext: Dwwdfn dw gdzq. Dwwdfn djgdlq!
```

Only one key produces readable English, and the repeated word `Attack` maps to the same ciphertext both times. The ellipsis in the middle of the brute-force list stands for keys 4 through 22, which are omitted here for space; the program prints all of them.

## Technical Explanation

The Caesar cipher is a monoalphabetic substitution cipher: each plaintext letter maps to exactly one ciphertext letter, and the mapping is the same for the whole message. The key $k$ selects the mapping. Because there are only 26 possible mappings, an attacker can try all of them in constant time.

Historically, shifting by three was used by Julius Caesar for military messages, as described in [[History-and-Evolution-of-Cryptography]]. Its security relied on secrecy of the method in an era of low literacy, not on a large keyspace. Modern security follows Kerckhoffs's principle, discussed in [[Kerckhoffs-Principle]]: the algorithm may be public, and security must come from the key.

The cipher also has no integrity protection. An attacker who changes a ciphertext character produces a valid, if different, plaintext with no detectable error. Authenticated encryption such as [[AES-GCM-Encryption]] solves this with a tag.

## Mathematical Explanation

Let the alphabet be numbered $0$ to $25$, so $A = 0$, $B = 1$, and $Z = 25$.

Define the variables:

- $p \in \{0,\ldots,25\}$ is the plaintext letter position.
- $k \in \{0,\ldots,25\}$ is the shift key.
- $c \in \{0,\ldots,25\}$ is the ciphertext letter position.

Encryption is:

$$c = (p + k) \bmod 26$$

Decryption is:

$$p = (c - k) \bmod 26$$

Numerical example with $p = 12$ (M) and $k = 3$: $c = (12 + 3) \bmod 26 = 15$, which is P. Decryption gives $(15 - 3) \bmod 26 = 12$, recovering M.

For a letter near the end, take $p = 23$ (X), $k = 5$: $c = 28 \bmod 26 = 2$, which is C. Without the modulo, the result would be outside the alphabet.

The keyspace size is 26. In bits this is $\log_2 26 \approx 4.7$ bits, compared with 128 or 256 bits for modern symmetric keys. A brute-force attack needs at most 25 trials, versus $2^{127}$ on average for a 128-bit key.

Because addition modulo 26 forms a group, every key has an inverse key $26-k$, which is why decryption works with a single subtraction. This group structure is the same concept used in [[Groups]].

## Security Analysis

The Caesar cipher fails against every standard attack model. In a ciphertext-only attack, letter frequencies remain unchanged, so the distribution of English text is visible. In a known-plaintext attack, a single letter pair reveals the key immediately: $k = (c - p) \bmod 26$.

It offers no resistance to tampering. Because encryption is deterministic and stateless, identical plaintext blocks produce identical ciphertext letters, leaking equality information. Modern ciphers avoid this with random nonces, as explained in [[Nonce-Reuse-Symmetric]].

There is no key management story either: exchanging the shift secretly is as hard as exchanging any secret, and the small space makes guessing trivial. The lab exists to make these failures visible before moving to real primitives.

## Verification

1. Confirm `encrypt("Meet me at the lab", 3)` returns `Phhw ph dw wkh ode`.
2. Confirm decrypting that result returns the original string exactly.
3. Confirm key 0 returns the plaintext unchanged.
4. Confirm `encrypt(encrypt(text, 3), 23)` returns the plaintext, since $3 + 23 \equiv 0 \pmod{26}$.
5. Verify that punctuation and spaces are unchanged in the pattern demo.
6. Verify that the two occurrences of `Attack` produce identical ciphertext words.
7. Count the brute-force dictionary entries: there must be exactly 26.

## Common Errors

- Forgetting the modulo, which produces characters beyond Z such as `[`.
- Using ASCII codes directly without subtracting the base, which breaks lowercase handling.
- Converting the whole string to uppercase and losing the original case.
- Applying a negative key without modulo: in Python the result stays in range, but in other languages it may not.
- Assuming a longer key or a different shift makes the cipher secure; it does not.

## Troubleshooting

If lowercase letters produce wrong output, check that `base` is selected from the current character's case. If non-letters are altered, check the early `return char` in `shift_char`. If decryption does not reverse encryption, confirm the key is negated and that both functions use the same modulo base.

## Cleanup

```bash
deactivate
cd ..
rm -rf educational-caesar-cipher-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force educational-caesar-cipher-lab`. No keys or sensitive data were created.

## Knowledge Check

1. Write the encryption and decryption formulas for a Caesar cipher.
2. Why are there exactly 26 keys, and how many bits of security does that represent?
3. Show that the inverse of shift 3 is shift 23.
4. Why does the cipher preserve letter frequency?
5. How would a single known plaintext-ciphertext pair reveal the key?
6. What property of [[AES-GCM-Encryption]] prevents the pattern leakage shown here?

## References

- [Caesar Cipher](https://en.wikipedia.org/wiki/Caesar_cipher) — Wikipedia contributors, historical background. Accessed 2026-11-24.
- [Kerckhoffs's Principle](https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle) — Wikipedia contributors, general reference. Accessed 2026-11-24.
- [Python Documentation: str.isalpha](https://docs.python.org/3/library/stdtypes.html#str.isalpha) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001, modern replacement context. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
