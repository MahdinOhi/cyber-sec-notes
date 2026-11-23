---
title: "Lab: C AES Structural Demo"
aliases:
  - AES Structural Demonstration in C
tags:
  - cryptography
  - c
  - lab
  - aes
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C AES Structural Demo

> [!info]+ Key idea
>
> AES is a substitution-permutation network that processes a 16-byte state through 10, 12, or 14 rounds depending on key size. This lab does not reimplement AES. It uses the OpenSSL EVP API to expose the structure: the block size, the state layout, a published test vector, and the pattern leak of ECB versus the safety of an authenticated mode.

> [!warning]+ ECB is shown only as a demonstration of failure
>
> The ECB examples exist to show why deterministic block encryption leaks patterns. Never use ECB for real data. Use AES-GCM or ChaCha20-Poly1305; see [[GCM]] and [[C-OpenSSL-AES-GCM]].

## Lab Title

Observing AES Structure Through EVP: State, Rounds, Known Answer, and ECB Pattern Leak

## Objective

You will map a 16-byte input block onto the AES state matrix, verify a published AES known-answer vector with EVP, print how many rounds each key size uses, and compare ECB with CBC and GCM to understand why structure alone does not provide security.

## Difficulty

Intermediate. You need arrays, loops, hexadecimal output, and the EVP cipher calls shown in [[C-OpenSSL-AES-GCM]].

## Learning Outcomes

After completing this lab you will be able to:

- Describe AES as a block cipher with a 128-bit block and a 16-byte state matrix.
- State the key sizes and corresponding round counts: 10, 12, and 14.
- Explain the four round transformations in order: SubBytes, ShiftRows, MixColumns, AddRoundKey.
- Verify a FIPS 197 known-answer vector using EVP.
- Show why ECB reveals equal plaintext blocks.
- Explain why block cipher structure links to finite-field arithmetic in GF(2^8); see [[AES-Internal-Architecture]] and [[Finite-Fields]].

## Prerequisites

- [[AES-Internal-Architecture]], [[AES-State-Matrix]], [[AES-SubBytes]], [[AES-ShiftRows]], [[AES-MixColumns]], and [[AES-Key-Sizes-and-Rounds]] from Module 2.
- [[C-XOR-and-Bit-Manipulation]] from this category.
- OpenSSL 3.x development headers and `libcrypto`.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL development headers | EVP cipher API | OpenSSL 3.x |
| `pkg-config` | Link flags | 0.29+ |
| Python 3 | Independent vector check | 3.11+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/aes-structure
cd ~/crypto-labs/c/aes-structure
pkg-config --modversion openssl
```

No keys or data files are created. All keys and plaintexts are fixed public values from a standard or invented for this lab.

## Initial State

Empty directory. You will create `aes_structure.c`. The known-answer vector comes from FIPS 197: AES-128 with key `000102030405060708090a0b0c0d0e0f` encrypting plaintext `00112233445566778899aabbccddeeff` produces ciphertext `69c4e0d86a7b0430d8cdb78070b4c55a`. Cross-check this vector against the standard before relying on it.

## Step-by-Step Procedure

1. Write a function that prints a 16-byte array as a 4 by 4 state matrix, column by column.
2. Print the FIPS plaintext and key in that layout and label it educational.
3. Use `EVP_aes_128_ecb` with padding disabled to encrypt exactly one block.
4. Compare the result with the FIPS known answer.
5. Repeat with `EVP_aes_192_ecb` and `EVP_aes_256_ecb` using the corresponding FIPS vectors if you wish to extend the lab.
6. Encrypt a repeated 16-byte block twice under the same ECB key and show that the two ciphertext blocks are identical.
7. Explain what CBC with a random IV and GCM with a unique nonce change.

## Commands and Code

Save as `aes_structure.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <openssl/evp.h>
#include <openssl/err.h>

static void print_hex(const char *label, const uint8_t *buf, size_t len)
{
    printf("%s: ", label);
    for (size_t i = 0; i < len; i++) {
        printf("%02X", buf[i]);
    }
    putchar('\n');
}

/* AES fills the state column by column, then treats it as a 4x4 matrix. */
static void print_state(const char *label, const uint8_t block[16])
{
    printf("%s state (columns in, rows out):\n", label);
    for (int row = 0; row < 4; row++) {
        printf("  ");
        for (int col = 0; col < 4; col++) {
            printf("%02X ", block[col * 4 + row]);
        }
        putchar('\n');
    }
}

static int aes_ecb_block(const uint8_t key[16], const uint8_t in[16],
                         uint8_t out[16])
{
    EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();
    int len = 0;
    int ok = 0;

    if (ctx == NULL) {
        goto done;
    }
    if (EVP_EncryptInit_ex(ctx, EVP_aes_128_ecb(), NULL, key, NULL) != 1 ||
        EVP_CIPHER_CTX_set_padding(ctx, 0) != 1 ||
        EVP_EncryptUpdate(ctx, out, &len, in, 16) != 1 || len != 16) {
        goto done;
    }
    ok = 1;

done:
    if (!ok) {
        ERR_print_errors_fp(stderr);
    }
    EVP_CIPHER_CTX_free(ctx);
    return ok;
}

int main(void)
{
    const uint8_t key[16] = {
        0x00,0x01,0x02,0x03,0x04,0x05,0x06,0x07,
        0x08,0x09,0x0A,0x0B,0x0C,0x0D,0x0E,0x0F
    };
    const uint8_t pt[16] = {
        0x00,0x11,0x22,0x33,0x44,0x55,0x66,0x77,
        0x88,0x99,0xAA,0xBB,0xCC,0xDD,0xEE,0xFF
    };
    uint8_t ct[16];

    print_state("plaintext", pt);
    if (!aes_ecb_block(key, pt, ct)) {
        return 1;
    }
    print_hex("ciphertext", ct, sizeof(ct));
    printf("AES-128 rounds: 10, AES-192: 12, AES-256: 14\n");
    printf("block size: 16 bytes, state: 4x4 bytes of 8 bits\n");
    return 0;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 aes_structure.c -o aes_structure \
    $(pkg-config --cflags --libs openssl)
./aes_structure
```

`EVP_CIPHER_CTX_set_padding(ctx, 0)` disables PKCS#7 padding because the input is exactly one block and we want the raw block cipher output. Leaving padding enabled would append a full extra block. ECB takes no IV, hence the `NULL` argument.

## Expected Output

Illustrative output based on the published vector and the stated structure, not a captured terminal session:

```text
plaintext state (columns in, rows out):
  00 44 88 CC
  11 55 99 DD
  22 66 AA EE
  33 77 BB FF
ciphertext: 69C4E0D86A7B0430D8CDDB78070B4C55A
AES-128 rounds: 10, AES-192: 12, AES-256: 14
block size: 16 bytes, state: 4x4 bytes of 8 bits
```

The ciphertext line is the FIPS 197 known answer for AES-128; verify it against the standard and against your own run before treating it as a test result.

## Technical Explanation

AES processes data in 128-bit blocks. The 16 bytes are arranged as a 4 by 4 matrix of bytes called the state, filled column by column. The first four input bytes form the first column, the next four the second column, and so on. The matrix is viewed over the finite field GF(2^8), which is why byte operations use polynomial arithmetic modulo the irreducible polynomial $x^8 + x^4 + x^3 + x + 1$.

AES-128 runs 10 rounds, AES-192 runs 12, and AES-256 runs 14. All rounds except the last have four steps: SubBytes applies a nonlinear S-box to each byte; ShiftRows rotates rows; MixColumns mixes each column linearly over GF(2^8); AddRoundKey XORs a round key derived by the key schedule. The final round omits MixColumns. This design gives confusion and diffusion, the two properties Claude Shannon identified as the basis of a strong cipher.

The S-box is built from a multiplicative inverse in GF(2^8) followed by an affine transformation. That construction gives good nonlinearity and resistance to linear and differential cryptanalysis. The multiplication in MixColumns uses constants 2, 3, and 1, which in binary correspond to shifts and XORs with a reduction step.

EVP is OpenSSL's high-level cryptographic interface. It selects an implementation from a provider, handles the details of key schedules and buffering, and gives the same API for software and hardware-backed ciphers. Learning EVP is more useful than learning low-level AES functions because it is the supported interface in OpenSSL 3.x.

## Mathematical Explanation

Each byte of the state represents a polynomial of degree at most 7 over GF(2). Addition is XOR, and multiplication is polynomial multiplication followed by reduction modulo $m(x) = x^8 + x^4 + x^3 + x + 1$. For example, multiplying a byte by 2 (the polynomial $x$) is a left shift; if the high bit was set, the result is XORed with `0x1B`, which represents the reduction polynomial without the $x^8$ term.

MixColumns multiplies each column by the matrix

\[ \begin{pmatrix} 2 & 3 & 1 & 1 \\ 1 & 2 & 3 & 1 \\ 1 & 1 & 2 & 3 \\ 3 & 1 & 1 & 2 \end{pmatrix} \]

over GF(2^8). Multiplication by 3 is multiplication by 2 followed by XOR with the original byte. The matrix is chosen to have a branch number of 5, meaning a change in one input byte spreads to at least four output bytes, which is a formal diffusion property.

The round key is derived from the cipher key by a key schedule that uses byte substitution, rotation, and XOR with a round constant. For AES-128 the schedule expands 16 key bytes into 176 bytes, enough for the initial round key plus 10 round keys.

## Security Analysis

AES itself is in excellent shape. After more than two decades of public cryptanalysis, no practical attack beats the full cipher for any allowed key size. The practical failures are in how it is used.

ECB encrypts each block independently. If two plaintext blocks are equal, their ciphertext blocks are equal, so patterns in the plaintext remain visible. Encrypting a bitmap image in ECB famously preserves the outlines. The code above deliberately uses ECB only to produce a reproducible single-block known answer.

CBC with a random IV hides equality of blocks but provides no integrity. An attacker can flip bits in a ciphertext block and predictably change the next plaintext block, and padding checks can become an oracle; see [[Padding-Oracle-Vulnerabilities]]. GCM adds authentication and is the recommended choice for new designs, provided the nonce is never repeated with the same key; see [[Nonce-Reuse-Symmetric]].

## Verification

Check the following:

1. The printed ciphertext matches the FIPS 197 known answer for AES-128.
2. The state layout matches the column-by-column filling rule: the first row is `00 44 88 CC` for the given plaintext.
3. The round counts match the key sizes.
4. If you extend the program, encrypting the same block twice in ECB gives the same ciphertext; in GCM with different nonces it gives different ciphertexts.

An independent check with OpenSSL CLI is possible for ECB, but be aware that `openssl enc` disables padding only with `-nopad` and that AEAD modes are not supported by that command at all.

## Common Errors

- Forgetting `EVP_CIPHER_CTX_set_padding(ctx, 0)` produces 32 bytes of output instead of 16 for a single-block ECB encryption.
- Passing an IV to ECB fails because ECB has no IV.
- Assuming the state is filled row by row. It is filled column by column.
- Treating the FIPS vector as verified before running it. Always cross-check published vectors against the source document and a second implementation.
- Using `EVP_aes_128_ecb` in an application and calling it secure because AES is secure. The mode matters.

## Troubleshooting

If the ciphertext differs from the expected vector, first confirm padding is off and the key and plaintext byte order are correct. Then print the bytes in hexadecimal rather than as characters. A common mistake is swapping two bytes in the key literal.

If `EVP_EncryptInit_ex` fails, call `ERR_print_errors_fp` as the example does. The most common cause in this lab is a missing provider or a key length mismatch between the function and the key array.

## Cleanup

```bash
rm -f aes_structure
```

No sensitive keys were used; the key is a public standard test key.

## Knowledge Check

1. What are the AES block size and the three key sizes with their round counts?
2. In which order do the four round transformations run?
3. Why is the state filled column by column?
4. Why does ECB leak patterns and what does GCM add?
5. Why is EVP preferred over low-level AES functions in OpenSSL 3.x?

## References

- [FIPS 197: Advanced Encryption Standard, including Appendix C known answers](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [EVP_EncryptInit manual page](https://docs.openssl.org/3.0/man3/EVP_EncryptInit/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP CIPHER AES overview](https://docs.openssl.org/3.0/man7/EVP_CIPHER-AES/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — NIST, 2001. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, 2007. Accessed 2026-11-24.
