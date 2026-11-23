---
title: "Lab: C Caesar Cipher"
aliases:
  - Caesar Cipher in C
  - Educational Caesar Lab
tags:
  - cryptography
  - c
  - lab
  - classical-cipher
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C Caesar Cipher

> [!info]+ Key idea
>
> The Caesar cipher shifts each letter by a fixed number of positions in the alphabet. It has only 26 possible keys, so it offers no real secrecy, but implementing it teaches character arithmetic, modular wrap-around, buffer discipline, and the difference between a toy transformation and a secure cipher.

> [!warning]+ Educational code only
>
> Never use this cipher to protect data. The entire keyspace can be searched by hand in seconds. All inputs in this lab are local string literals with no real content.

## Lab Title

Implementing the Caesar Shift in C with Safe Buffer Handling

## Objective

You will write a C program that shifts alphabetic characters while leaving other characters unchanged, handles negative shifts correctly, enforces buffer bounds, and demonstrates a brute-force key search that recovers the plaintext from ciphertext alone.

## Difficulty

Beginner. You need character arrays, loops, functions, and the modulo operator.

## Learning Outcomes

After completing this lab you will be able to:

- Implement a Caesar shift with correct wrap-around at the end of the alphabet.
- Preserve case, spaces, and punctuation deliberately.
- Explain why `%` on negative numbers needs care in C.
- Use fixed-size buffers safely with `fgets` and explicit length checks.
- Brute-force all 26 keys and explain why frequency analysis or readable text identifies the right one.
- Relate this cipher to modern shift-based ciphers such as ChaCha20; see [[Caesar-Cipher]] and [[ChaCha20]].

## Prerequisites

- [[Classical-Cryptography]] and [[Caesar-Cipher]] from Module 2.
- [[Modular-Arithmetic]] from Module 1.
- Basic C strings and `stdio.h`.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile the program | GCC 12+ / Clang 15+ |
| Shell | Run binary | any |
| Text editor | Edit source | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/caesar
cd ~/crypto-labs/c/caesar
```

No keys, files, or network connections are involved. The demo uses text held in memory.

## Initial State

Empty directory. You will create `caesar.c`. The sample plaintext is the invented sentence `Meet me at the lab at ten`, which contains spaces and lower-case letters. Shifting by 3 gives `Phhw ph dw wkh ode dw whq`.

## Step-by-Step Procedure

1. Write a helper that shifts one character and leaves non-letters alone.
2. Add an encrypt function that processes a whole buffer in place.
3. Add a decrypt function that calls the same helper with the negated key.
4. Compile and run on the sample text.
5. Normalise the key with `((key % 26) + 26) % 26` so negative keys work.
6. Loop over all 26 keys and print each candidate decryption.
7. Identify the readable line and confirm it matches the original.

## Commands and Code

Save as `caesar.c`:

```c
#include <stdio.h>
#include <string.h>

#define BUF_SIZE 256

/* Normalise any integer key into the range 0..25. */
static int normalise_key(int key)
{
    int k = key % 26;
    return k < 0 ? k + 26 : k;
}

/* Shift one alphabetic character; copy everything else unchanged. */
static char shift_char(char ch, int key)
{
    if (ch >= 'a' && ch <= 'z') {
        return (char)('a' + (ch - 'a' + key) % 26);
    }
    if (ch >= 'A' && ch <= 'Z') {
        return (char)('A' + (ch - 'A' + key) % 26);
    }
    return ch;
}

/* Apply a Caesar shift to every byte of a NUL-terminated string. */
static void caesar(char *text, int key)
{
    int k = normalise_key(key);
    for (size_t i = 0; i < strlen(text); i++) {
        text[i] = shift_char(text[i], k);
    }
}

int main(void)
{
    char plaintext[BUF_SIZE] = "Meet me at the lab at ten";
    char ciphertext[BUF_SIZE];
    char candidate[BUF_SIZE];

    size_t len = strlen(plaintext);
    if (len >= BUF_SIZE) {
        fprintf(stderr, "input too long\n");
        return 1;
    }

    memcpy(ciphertext, plaintext, len + 1);
    caesar(ciphertext, 3);
    printf("plaintext : %s\n", plaintext);
    printf("ciphertext: %s\n", ciphertext);

    memcpy(candidate, ciphertext, len + 1);
    caesar(candidate, -3);
    printf("decrypted : %s\n", candidate);
    if (strcmp(candidate, plaintext) != 0) {
        fprintf(stderr, "round trip failed\n");
        return 1;
    }

    printf("\nbrute force over all 26 keys:\n");
    for (int k = 0; k < 26; k++) {
        memcpy(candidate, ciphertext, len + 1);
        caesar(candidate, k);
        printf("key %2d: %s\n", k, candidate);
    }

    return 0;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 caesar.c -o caesar
./caesar
```

The `BUF_SIZE` constant bounds every buffer. The explicit `len >= BUF_SIZE` check prevents a overflow before `memcpy`. Note that `strlen` is called inside the `caesar` loop condition; that is O(n^2) for long strings, which is harmless here but worth fixing in production code by passing the length as a parameter.

## Expected Output

Illustrative output from the program logic, not a captured session:

```text
plaintext : Meet me at the lab at ten
ciphertext: Phhw ph dw wkh ode dw whq
decrypted : Meet me at the lab at ten

brute force over all 26 keys:
key  0: Phhw ph dw wkh ode dw whq
key  1: Oggo og cv vjg ncd cv vgp
key  2: Nfnn nf bu uif mbc bu ufo
key  3: Meet me at the lab at ten
...
```

Only key 3 produces readable English. In a real cryptanalysis you would not know the plaintext in advance; you would recognise readable words or use letter-frequency statistics as in [[Frequency-Analysis]].

## Technical Explanation

The Caesar shift maps each letter to the letter `key` positions later in the alphabet, wrapping from Z back to A. In C, characters are small integers using the platform character encoding. For the letters A to Z and a to z, the ASCII and Unicode code points are contiguous, so `ch - 'a'` gives a value from 0 to 25. Adding the key and reducing modulo 26 gives the shifted index, and adding `'a'` converts back to a character.

The program deliberately checks upper-case and lower-case ranges separately so that case is preserved. Non-letters are copied unchanged, which keeps spaces and punctuation readable. A different design choice would be to strip punctuation and force upper case, which is what many classical-cipher exercises do; either is fine as long as the choice is stated.

The modulo operator in C does not behave like the mathematical modulo for negative operands. In C, `-1 % 26` is `-1`, not 25. The `normalise_key` function fixes this by adding 26 when the result is negative. This pattern appears everywhere in modular code and is the C equivalent of writing $k \bmod 26$ in mathematics.

The brute-force loop works because the keyspace has only 26 elements. Trying them all is instant. This is the simplest possible illustration of a keyspace that is too small to resist exhaustive search; see [[Keys-and-Keyspaces]] and [[Brute-Force-Attacks-Crypto]].

### Refactoring the demo for reuse

The example calls `strlen` inside the loop condition. That is harmless for a short string but wasteful for a long one, and it hides an assumption: the buffer must be NUL-terminated. A better interface passes the length explicitly, just as the C standard library does for functions such as `fwrite`. Try changing `caesar` to take `(char *text, size_t len, int key)` and update every caller. The exercise teaches a habit that matters in real cryptographic code, where buffers often arrive with an explicit length and may contain embedded NUL bytes.

Two more edge cases are worth testing. An empty string should be returned unchanged, and a key of 26 should behave exactly like a key of 0 because the normalisation wraps it to zero. If either case fails, the bug is in the normalisation or in the loop bounds. Finally, note that the contiguous-letter assumption holds for ASCII and UTF-8 but not for every encoding ever used. State that assumption in code comments so a future port does not silently break it.

## Mathematical Explanation

Represent A through Z as the numbers 0 through 25. Encryption is the affine map with multiplier 1:

\[ c = (p + k) \bmod 26, \qquad p = (c - k) \bmod 26 \]

where $p$ is the plaintext letter index, $c$ the ciphertext index, and $k$ the key. Because addition modulo 26 forms a group, subtracting the key always recovers the plaintext. The inverse of a Caesar shift with key $k$ is a shift with key $26-k$.

The key space is $\mathbb{Z}_{26}$, the integers modulo 26, with 26 elements. Even if an attacker cannot read the language, trying all candidates costs at most 26 decryptions. For comparison, AES-128 has $2^{128}$ keys, which is why brute force is not a practical attack against it.

A general affine cipher uses $c = (ap + b) \bmod 26$ and requires $\gcd(a,26)=1$ so that $a$ has an inverse. The Caesar cipher is the special case $a = 1$. This connection is explored in [[Monoalphabetic-Substitution-Cipher]] and [[C-Substitution-Cipher]].

## Security Analysis

The Caesar cipher provides no confidentiality against any attacker who knows the method. It preserves letter frequencies, word lengths, and spacing. A single known plaintext letter reveals the entire key, and a ciphertext-only attacker can identify the key by finding the shift that produces the most common English letter distribution.

There is also no integrity. An attacker can alter any character without detection. There is no nonce or IV, so identical plaintext letters always map to identical ciphertext letters. In modern terms the cipher is deterministic and unauthenticated, both of which are disqualifying for real use.

The educational value is in the mechanics. The same modular arithmetic, byte-buffer discipline, and key-normalisation patterns reappear in real implementations. What changes is the key size, the nonlinearity, and the presence of authentication.

## Verification

Verify the following by inspection and by running the program:

- Shifting `A` by 3 gives `D`; shifting `Z` by 3 gives `C`.
- Shifting with key 0 leaves the text unchanged.
- Encrypting with key 3 and decrypting with key -3 returns the original.
- The brute-force loop contains exactly one line equal to the plaintext.

You can also check the arithmetic independently with Python:

```python
s = "Meet me at the lab at ten"
print("".join(chr(ord(c)+3) if c.islower() else c for c in s))
```

## Common Errors

- Forgetting to add 26 when the normalised key is negative produces out-of-range characters.
- Using `char` arithmetic without range checks can create characters outside the printable alphabet.
- Calling `strlen` on a buffer that was not NUL-terminated reads past the end. Always copy `len + 1` bytes when duplicating a string.
- Assuming every platform uses ASCII. The contiguous-letter assumption holds for ASCII and UTF-8 but not for all historical encodings; state the assumption.
- Printing the ciphertext with `%s` after stripping NUL bytes would read beyond the buffer.

## Troubleshooting

If wrap-around looks wrong at the alphabet boundary, print the numeric value of `ch - 'a'` before and after shifting. The value must stay in the range 0 to 25.

If the round trip fails only for upper-case letters, check that the two range conditions use the correct constants and that the second branch starts from `'A'` rather than `'a'`.

## Cleanup

```bash
rm -f caesar
```

No files or secrets need secure deletion.

## Knowledge Check

1. What is the ciphertext of `XYZ` with key 4?
2. Why does `((key % 26) + 26) % 26` work for negative keys?
3. How many keys does the Caesar cipher have, and why is that a problem?
4. Why does the cipher preserve letter-frequency patterns?
5. Name one design change that would turn this into a modern secure cipher, and explain what would still be missing.

## References

- [Caesar cipher](https://www.britannica.com/topic/Caesar-cipher) — Encyclopaedia Britannica, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [C standard library character handling](https://en.cppreference.com/w/c/string/byte/isalpha) — cppreference, current. Accessed 2026-11-24.
- [GCC warnings documentation](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) — GNU Project, current. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1: Classical cryptosystems](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, Oorschot, Vanstone, 1996. Accessed 2026-11-24.
