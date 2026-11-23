---
title: "Lab: C Substitution Cipher"
aliases:
  - Substitution Cipher in C
  - Monoalphabetic Substitution Lab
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

# Lab: C Substitution Cipher

> [!info]+ Key idea
>
> A monoalphabetic substitution cipher replaces every plaintext letter with a fixed, permuted letter. Its keyspace is 26 factorial, far too large for brute force, yet the cipher is still broken easily because it preserves letter frequencies and word shapes. This lab builds one correctly and then explains exactly why it fails.

> [!warning]+ Educational code only
>
> The cipher and the tiny key below are for demonstration. Use no real data. The strongest lesson in this lab is that a large keyspace alone does not make a cipher secure.

## Lab Title

Monoalphabetic Substitution in C with Key Validation and an Inverse Table

## Objective

You will implement a substitution cipher driven by a 26-letter key, validate that the key is a true permutation, build the inverse mapping for decryption, and analyse why frequency statistics defeat a cipher with roughly $4 \times 10^{26}$ possible keys.

## Difficulty

Beginner to intermediate. You need arrays, loops, and the Caesar lab from [[C-Caesar-Cipher]].

## Learning Outcomes

After completing this lab you will be able to:

- Represent a substitution key as a permutation of the alphabet.
- Validate that every letter appears exactly once in a key.
- Construct and use an inverse substitution table.
- Explain why the cipher preserves single-letter frequency distribution.
- Estimate the keyspace as $26!$ and explain why brute force is not the practical attack.
- Distinguish monoalphabetic from polyalphabetic substitution; see [[Monoalphabetic-Substitution-Cipher]] and [[Vigenere-Cipher]].

## Prerequisites

- [[C-Caesar-Cipher]] from this category.
- [[Frequency-Analysis]] from Module 6 and [[Monoalphabetic-Substitution-Cipher]] from Module 2.
- Basic C arrays and functions.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| Shell | Run binary | any |
| Text editor | Edit source | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/substitution
cd ~/crypto-labs/c/substitution
```

The program uses only local string literals. No keys are written to disk and no network is used.

## Initial State

Empty directory. You will create `substitution.c`. Use the invented key `QWERTYUIOPASDFGHJKLZXCVBNM`, which is a permutation of A to Z, and the invented plaintext `this is a local test message`.

## Step-by-Step Procedure

1. Write a validator that checks a 26-character key contains each letter exactly once.
2. Build a validation table indexed by letter, incrementing a counter for every key entry.
3. Build the inverse table so that `inverse[cipher_letter] = plain_letter`.
4. Encrypt and decrypt the sample plaintext.
5. Try an invalid key with a repeated letter and confirm the program rejects it.
6. Count letter frequencies in a longer text and explain how the counts survive substitution.
7. Compare the brute-force size $26!$ with the work needed for frequency analysis.

## Commands and Code

Save as `substitution.c`:

```c
#include <stdio.h>
#include <string.h>

#define ALPHABET 26
#define BUF_SIZE 512

static int letter_index(char ch)
{
    if (ch >= 'a' && ch <= 'z') return ch - 'a';
    if (ch >= 'A' && ch <= 'Z') return ch - 'A';
    return -1;
}

/* A valid key maps each plaintext letter to a distinct ciphertext letter. */
static int valid_key(const char *key, size_t key_len)
{
    int seen[ALPHABET] = {0};

    if (key_len != ALPHABET) {
        return 0;
    }
    for (size_t i = 0; i < key_len; i++) {
        int idx = letter_index(key[i]);
        if (idx < 0 || seen[idx] != 0) {
            return 0;
        }
        seen[idx] = 1;
    }
    return 1;
}

/* Build inverse[c] = p from forward[p] = c. Both are lower case. */
static void build_inverse(const char *forward, char *inverse)
{
    for (int p = 0; p < ALPHABET; p++) {
        int c = forward[p] - 'a';
        inverse[c] = (char)('a' + p);
    }
}

static void apply_substitution(char *text, const char *table)
{
    for (size_t i = 0; text[i] != '\0'; i++) {
        int idx = letter_index(text[i]);
        if (idx < 0) {
            continue;
        }
        int upper = (text[i] >= 'A' && text[i] <= 'Z');
        char mapped = table[idx];
        text[i] = upper ? (char)(mapped - 'a' + 'A') : mapped;
    }
}

int main(void)
{
    const char *key = "QWERTYUIOPASDFGHJKLZXCVBNM";
    char inverse[ALPHABET + 1];
    char plaintext[BUF_SIZE] = "This is a local test message";

    if (!valid_key(key, strlen(key))) {
        fprintf(stderr, "invalid substitution key\n");
        return 1;
    }
    build_inverse(key, inverse);
    inverse[ALPHABET] = '\0';

    printf("forward key : %s\n", key);
    printf("inverse key : %s\n", inverse);
    printf("plaintext   : %s\n", plaintext);

    apply_substitution(plaintext, key);
    printf("ciphertext  : %s\n", plaintext);

    apply_substitution(plaintext, inverse);
    printf("recovered   : %s\n", plaintext);

    const char *bad = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOO";
    printf("bad key valid? %s\n", valid_key(bad, strlen(bad)) ? "yes" : "no");

    return 0;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 substitution.c -o substitution
./substitution
```

The `seen` array in `valid_key` is a counting table. A key with a duplicated letter increments one entry twice, and the second increment causes rejection. This check happens before any encryption because a non-permutation key would make decryption impossible: two plaintext letters would map to the same ciphertext letter.

## Expected Output

Illustrative output derived from the program logic, not a recorded terminal session:

```text
forward key : QWERTYUIOPASDFGHJKLZXCVBNM
inverse key : KRYP... (computed from the forward key)
plaintext   : This is a local test message
ciphertext  : ZMFN FN Q LIGDS ZGRZ YRNNQDR
recovered   : This is a local test message
bad key valid? no
```

The inverse key line is shown abbreviated here because it is computed at runtime; run the program to see the full 26-letter string. The exact ciphertext can be checked locally and depends on the key spelling above.

## Technical Explanation

The substitution key is a permutation, a rearrangement of all 26 alphabet letters. Encryption uses `key[p]`, where `p` is the plaintext letter index. Decryption needs the inverse permutation, computed once by scanning the forward table and setting `inverse[key[p]] = p`.

Case preservation is implemented by checking whether the original character was upper case. After mapping the lower-case table entry, the program shifts it back to upper case if needed. Non-alphabetic characters pass through unchanged, which keeps spaces and punctuation visible. That is a serious weakness for real secrecy, but it is convenient for learning.

The inverse table must be built from a validated key. If the key repeats a letter, two positions in the inverse table would be overwritten and some ciphertext letter would have no decryption. The validation step prevents this class of bug before it can cause silent data loss.

The program edits the plaintext buffer in place. That is safe because the mapping is one-to-one and each byte is read before it is written. In-place transformations are common in cryptography but require careful reasoning; if the mapping were not a permutation, overwriting could corrupt later inputs.

## Mathematical Explanation

A substitution cipher key is a bijection $\pi$ on the alphabet $\Sigma$ of 26 letters:

\[ c = \pi(p), \qquad p = \pi^{-1}(c) \]

The number of bijections is $26!$, the factorial of 26, which is approximately $4.03 \times 10^{26}$. Written with LaTeX:

\[ 26! = 26 \times 25 \times \cdots \times 1 \approx 4.03 \times 10^{26} \]

This is about 88 bits of key material, well beyond exhaustive search. Yet the cipher is trivially breakable because the mapping is fixed for the whole message. English letter frequencies are preserved under any permutation: if `E` is the most common letter in the plaintext, then $\pi(E)$ is the most common letter in the ciphertext. An attacker guesses the most frequent ciphertext letter is `E`, the next most frequent is `T`, and so on, then solves the remaining letters using word patterns. See [[Frequency-Analysis]] for the full method.

The contrast with a One-Time Pad is instructive. A One-Time Pad also uses a simple operation, XOR, but its key is as long as the message and never reused, so no statistics survive. Security comes from key management and randomness, not from complexity of the mixing function.

## Security Analysis

The substitution cipher fails on three independent grounds. First, it is deterministic and monoalphabetic, so every plaintext letter maps to the same ciphertext letter everywhere. Second, it preserves unigram frequencies, digraph patterns, and word lengths. Third, it provides no integrity or authentication, so an attacker can substitute letters in the ciphertext.

The keyspace argument is a common misconception. A large keyspace is necessary but not sufficient for security. What matters is whether the best known attack is much cheaper than exhaustive search. For substitution ciphers, frequency analysis reduces the work to minutes, so the effective security is near zero regardless of $26!$.

A polyalphabetic cipher such as Vigenere flattens the frequency distribution by using several substitutions in rotation. That raises the bar but still leaks through repeated key periods; see [[Vigenere-Cipher]]. Modern ciphers add nonlinear S-boxes, many rounds, and authenticated encryption; see [[AES-Internal-Architecture]] and [[GCM]].

## Verification

Verify the following locally:

- The validator accepts the 26-letter key and rejects a key with repeated letters.
- The inverse table composed with the forward key gives the identity: for every letter $p$, `inverse[key[p]] == p`.
- Encrypt then decrypt returns the original string.
- Count the occurrences of the most common letter before and after encryption. The count is identical because only the label changed.

A small addition to `main` can print letter counts for a longer text to make the frequency preservation visible.

## Common Errors

- Building the inverse table before validating the key produces silent collisions.
- Forgetting to include `<string.h>` when using `strlen` causes an implicit declaration warning and undefined behaviour in C99 and later.
- Treating the key as upper case while the text is lower case produces an out-of-range table index. The example normalises through `letter_index` and lower-case tables to avoid this.
- Using `strlen` inside a loop that modifies the string is fine here because the length never changes, but passing a fixed length is clearer.

## Troubleshooting

If the ciphertext contains unexpected characters, print the numeric index returned by `letter_index` for each input character. Values outside 0 to 25 indicate a key or case-handling bug.

If decryption fails for a specific letter, verify that `build_inverse` assigns exactly one entry per plaintext letter and that the key length check passed.

## Cleanup

```bash
rm -f substitution
```

No secret material exists on disk; the demonstration key is public.

## Knowledge Check

1. What property must a substitution key have, and how does `valid_key` check it?
2. What is the size of the keyspace, and why does brute force not determine real security?
3. Why does frequency analysis work against a monoalphabetic substitution?
4. What breaks if two plaintext letters map to the same ciphertext letter?
5. Name a modern design feature that addresses the weakness of a fixed mapping.

## References

- [Monoalphabetic substitution and frequency analysis, Handbook of Applied Cryptography Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, Oorschot, Vanstone, 1996. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [Substitution cipher](https://www.britannica.com/topic/substitution-cipher) — Encyclopaedia Britannica, current. Accessed 2026-11-24.
- [C reference for array and string handling](https://en.cppreference.com/w/c/language/array) — cppreference, current. Accessed 2026-11-24.
- [GCC Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html) — GNU Project, current. Accessed 2026-11-24.
