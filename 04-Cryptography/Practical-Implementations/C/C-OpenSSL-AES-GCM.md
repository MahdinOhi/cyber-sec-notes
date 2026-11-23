---
title: "Lab: C OpenSSL AES-GCM with EVP"
aliases:
  - AES-GCM in C
  - EVP AEAD Lab
tags:
  - cryptography
  - c
  - openssl
  - lab
  - aead
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C OpenSSL AES-GCM with EVP

> [!info]+ Key idea
>
> AES-GCM is an authenticated encryption mode: it provides confidentiality, integrity, and authenticity in one operation. The EVP API handles the counter mode, the GHASH authentication, and the 16-byte tag. This lab encrypts and decrypts with AAD, demonstrates authentication failure on tampering, and enforces a fresh nonce for every message.

> [!warning]+ Nonce reuse destroys GCM security
>
> Reusing a key and nonce pair in GCM leaks the XOR of two plaintexts and can reveal the authentication key. Never reuse a nonce under the same key. See [[Nonce-Reuse-Symmetric]] and [[GCM]].

## Lab Title

Authenticated Encryption and Decryption with EVP_aes_256_gcm

## Objective

You will implement GCM encryption with a 32-byte key, a 12-byte nonce, and optional additional authenticated data, then implement decryption that rejects modified ciphertext or a modified tag. You will inspect the tag, explain what AAD authenticates, and explain why the CLI `openssl enc` command cannot be used for GCM.

## Difficulty

Intermediate. You need the EVP cipher pattern from [[C-AES-Structural-Demo]] and the random generation from [[C-OpenSSL-Random-Bytes]].

## Learning Outcomes

After completing this lab you will be able to:

- Initialise an EVP cipher context for AES-256-GCM.
- Set a 12-byte IV with `EVP_CTRL_AEAD_SET_IVLEN`.
- Provide additional authenticated data before plaintext.
- Retrieve a 16-byte tag after encryption and set it before decryption.
- Detect authentication failure through `EVP_DecryptFinal_ex`.
- Explain why `openssl enc` deliberately does not support AEAD modes.

## Prerequisites

- [[GCM]], [[Authenticated-Encryption]], and [[AEAD]] from Module 2.
- [[C-OpenSSL-Random-Bytes]] and [[C-AES-Structural-Demo]] from this category.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL headers and libcrypto | EVP cipher API | 3.x |
| `pkg-config` | Link flags | 0.29+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/aes-gcm
cd ~/crypto-labs/c/aes-gcm
pkg-config --modversion openssl
```

The program writes no files. The key, nonce, and tag exist only in memory. In a real application the nonce and tag are stored or transmitted with the ciphertext, while the key is kept secret.

## Initial State

Empty directory. You will create `gcm_demo.c`. The plaintext is an invented string, the AAD is an invented header, and the key and nonce are fixed public test values so output is reproducible. For real use, generate the key and nonce with `RAND_bytes` as shown in [[C-OpenSSL-Random-Bytes]].

## Step-by-Step Procedure

1. Write `gcm_encrypt` with the EVP sequence: create context, select cipher, set IV length, initialise key and IV, feed AAD, encrypt, finalise, get tag.
2. Write `gcm_decrypt` with the mirrored sequence and `EVP_CTRL_AEAD_SET_TAG` before the final call.
3. Run a successful round trip and print the ciphertext and tag.
4. Flip one byte of the ciphertext and confirm decryption fails.
5. Flip one byte of the tag and confirm decryption fails.
6. Change the AAD and confirm decryption fails.
7. Explain what each failure proves about authenticated encryption.

## Commands and Code

Save as `gcm_demo.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <openssl/evp.h>
#include <openssl/err.h>

#define KEY_LEN 32
#define IV_LEN 12
#define TAG_LEN 16

static void print_hex(const char *label, const uint8_t *buf, size_t len)
{
    printf("%s (%zu): ", label, len);
    for (size_t i = 0; i < len; i++) {
        printf("%02X", buf[i]);
    }
    putchar('\n');
}

static int gcm_encrypt(const uint8_t *key, const uint8_t *iv,
                       const uint8_t *aad, size_t aad_len,
                       const uint8_t *pt, size_t pt_len,
                       uint8_t *ct, uint8_t *tag)
{
    EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();
    int len = 0, total = 0;
    int ok = 0;

    if (ctx == NULL) goto done;
    if (EVP_EncryptInit_ex(ctx, EVP_aes_256_gcm(), NULL, NULL, NULL) != 1) goto done;
    if (EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_AEAD_SET_IVLEN, IV_LEN, NULL) != 1) goto done;
    if (EVP_EncryptInit_ex(ctx, NULL, NULL, key, iv) != 1) goto done;

    if (aad != NULL && aad_len > 0) {
        if (EVP_EncryptUpdate(ctx, NULL, &len, aad, (int)aad_len) != 1) goto done;
    }
    if (EVP_EncryptUpdate(ctx, ct, &len, pt, (int)pt_len) != 1) goto done;
    total = len;
    if (EVP_EncryptFinal_ex(ctx, ct + total, &len) != 1) goto done;
    total += len;
    if (EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_AEAD_GET_TAG, TAG_LEN, tag) != 1) goto done;
    ok = (total == (int)pt_len);

done:
    if (!ok) ERR_print_errors_fp(stderr);
    EVP_CIPHER_CTX_free(ctx);
    return ok;
}

static int gcm_decrypt(const uint8_t *key, const uint8_t *iv,
                       const uint8_t *aad, size_t aad_len,
                       const uint8_t *ct, size_t ct_len,
                       const uint8_t *tag, uint8_t *pt)
{
    EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();
    int len = 0, total = 0;
    int ok = 0;

    if (ctx == NULL) goto done;
    if (EVP_DecryptInit_ex(ctx, EVP_aes_256_gcm(), NULL, NULL, NULL) != 1) goto done;
    if (EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_AEAD_SET_IVLEN, IV_LEN, NULL) != 1) goto done;
    if (EVP_DecryptInit_ex(ctx, NULL, NULL, key, iv) != 1) goto done;

    if (aad != NULL && aad_len > 0) {
        if (EVP_DecryptUpdate(ctx, NULL, &len, aad, (int)aad_len) != 1) goto done;
    }
    if (EVP_DecryptUpdate(ctx, pt, &len, ct, (int)ct_len) != 1) goto done;
    total = len;
    if (EVP_CIPHER_CTX_ctrl(ctx, EVP_CTRL_AEAD_SET_TAG, TAG_LEN,
                            (void *)tag) != 1) goto done;
    if (EVP_DecryptFinal_ex(ctx, pt + total, &len) != 1) goto done;
    total += len;
    ok = (total == (int)ct_len);

done:
    if (!ok) ERR_print_errors_fp(stderr);
    EVP_CIPHER_CTX_free(ctx);
    return ok;
}

int main(void)
{
    const uint8_t key[KEY_LEN] = {0};  /* fixed test key: not for real use */
    const uint8_t iv[IV_LEN] = {0};    /* fixed test nonce: not for real use */
    const uint8_t aad[] = "lab-header";
    const uint8_t pt[] = "authenticated encryption demo";
    const size_t pt_len = sizeof(pt) - 1;
    const size_t aad_len = sizeof(aad) - 1;

    uint8_t ct[128], tag[TAG_LEN], recovered[128];

    if (!gcm_encrypt(key, iv, aad, aad_len, pt, pt_len, ct, tag)) return 1;
    print_hex("ciphertext", ct, pt_len);
    print_hex("tag", tag, TAG_LEN);

    if (!gcm_decrypt(key, iv, aad, aad_len, ct, pt_len, tag, recovered)) {
        printf("decryption failed unexpectedly\n");
        return 1;
    }
    printf("recovered: %.*s\n", (int)pt_len, (char *)recovered);

    ct[0] ^= 1u;
    printf("tampered ciphertext rejected? %s\n",
           gcm_decrypt(key, iv, aad, aad_len, ct, pt_len, tag, recovered)
           ? "NO" : "yes");
    ct[0] ^= 1u;

    tag[0] ^= 1u;
    printf("tampered tag rejected? %s\n",
           gcm_decrypt(key, iv, aad, aad_len, ct, pt_len, tag, recovered)
           ? "NO" : "yes");
    tag[0] ^= 1u;

    printf("wrong AAD rejected? %s\n",
           gcm_decrypt(key, iv, (const uint8_t *)"other", 5,
                       ct, pt_len, tag, recovered) ? "NO" : "yes");

    return 0;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 gcm_demo.c -o gcm_demo \
    $(pkg-config --cflags --libs openssl)
./gcm_demo
```

Several details matter. The IV length control must be applied before the call that supplies the key and IV. AAD is fed with a `NULL` output pointer. The tag is retrieved only after `EVP_EncryptFinal_ex` and must be set before `EVP_DecryptFinal_ex`, because that is where authentication is actually checked. The cast of `tag` to `void *` is required by the older `EVP_CIPHER_CTX_ctrl` signature even though the library does not modify it.

## Expected Output

Illustrative output. The exact ciphertext and tag come from the fixed all-zero key and nonce in the program and were not recorded here:

```text
ciphertext (29): XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
tag (16): XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
recovered: authenticated encryption demo
tampered ciphertext rejected? yes
tampered tag rejected? yes
wrong AAD rejected? yes
```

Replace the placeholders with actual output from your run. Never present unverified bytes as a known answer.

## Technical Explanation

GCM combines CTR mode encryption with GHASH authentication. The counter mode encrypts a counter block and XORs it with plaintext, giving confidentiality. GHASH computes a polynomial hash over the ciphertext and the AAD using a key derived from the AES key, producing a 16-byte tag. The recipient recomputes the tag and compares it before releasing plaintext.

AAD stands for additional authenticated data. It is authenticated but not encrypted. Typical AAD includes packet headers, version numbers, or identifiers that must be bound to the ciphertext but must remain visible for routing. Changing even one bit of AAD makes the tag check fail.

The EVP sequence is deliberately explicit. The first `EVP_EncryptInit_ex` selects the algorithm without a key; the control sets the IV length; the second initialisation supplies the key and IV. This order is required because the default GCM IV length is 12 bytes in most cases, but the explicit control makes the code portable and documents the choice. For a different nonce length you would change `IV_LEN`.

Authentication failure is reported by `EVP_DecryptFinal_ex`, not by `EVP_DecryptUpdate`. The plaintext bytes produced by the update call are unauthenticated and must be withheld from the application until the final call succeeds. Production code should buffer decrypted output and release it only after successful verification.

## Mathematical Explanation

GCM uses a 128-bit hash key $H = \text{AES}_K(0^{128})$. For authenticated data blocks $A_i$ and ciphertext blocks $C_j$, GHASH computes

\[ T = ((A_1 H \oplus A_2 H^2 \oplus \cdots) \oplus (C_1 H \oplus C_2 H^2 \oplus \cdots) \oplus L) \cdot H \]

where operations are in GF(2^128), $L$ encodes the lengths of AAD and ciphertext, and the final tag is $\text{AES}_K(J_0) \oplus T$ with $J_0$ derived from the nonce.

The security bound for GCM with random 96-bit nonces is roughly $\sigma^2 / 2^{128}$ for privacy and $q^2 / 2^{128} + v / 2^{96}$ for authenticity, where $\sigma$ is the number of blocks encrypted, $q$ the number of messages, and $v$ the number of forgery attempts. These bounds degrade sharply with nonce reuse, which is why uniqueness is a hard requirement rather than a recommendation.

The tag length of 16 bytes gives a forgery probability of about $2^{-128}$ per attempt. Truncating the tag to 8 bytes raises that to $2^{-64}$ and is sometimes done for bandwidth reasons, but it must be a conscious protocol decision.

## Security Analysis

GCM gives confidentiality and integrity together, which is why it is the default in TLS 1.3 and many modern protocols. The main risks are implementation and operational. Nonce reuse is the dominant failure. Other issues include using a truncated tag without analysis, releasing plaintext before tag verification, and comparing tags with a non-constant-time function.

The example uses a fixed all-zero key and nonce so that output is reproducible. That is acceptable only because it is a demonstration. Real code must generate the key with `RAND_priv_bytes` and ensure the nonce is unique for every message under that key. The CLI `openssl enc` command explicitly refuses AEAD modes because it streams output before a tag can be validated and puts nonce management entirely on the user; the man page recommends `openssl cms` for bulk encryption. See [[OpenSSL-Symmetric-Encryption]].

## Verification

Verify the following in your run:

- The recovered plaintext equals the original.
- Flipping any ciphertext byte causes rejection.
- Flipping any tag byte causes rejection.
- Changing AAD causes rejection.
- Two encryptions with different nonces produce different ciphertexts for the same plaintext.

These negative tests are the core of an AEAD test suite. A positive round trip alone proves very little.

## Common Errors

- Setting the IV length control after the second init call silently uses the wrong IV length.
- Calling `EVP_EncryptFinal_ex` before retrieving the tag produces an invalid tag.
- Forgetting to feed AAD before ciphertext changes the GHASH computation and breaks decryption.
- Treating `EVP_DecryptUpdate` output as valid before `EVP_DecryptFinal_ex` succeeds.
- Using the same nonce twice. This is a security failure, not merely a bug.

## Troubleshooting

If decryption always fails, print the key, IV, AAD, and tag in hexadecimal on both sides and compare them byte by byte. Pay attention to the distinction between `sizeof(string)` and `strlen(string)`; the examples subtract one to exclude the NUL byte.

If the tag check fails only for long messages, check the integer casts on lengths. `EVP_EncryptUpdate` takes an `int` length, so messages longer than `INT_MAX` must be processed in chunks.

## Cleanup

```bash
rm -f gcm_demo
```

No files were created. If you adapt the code to real keys, cleanse the key buffer with `OPENSSL_cleanse` on every exit path; see [[C-Memory-and-Cleanup]].

## Knowledge Check

1. What two primitives does GCM combine?
2. What does AAD authenticate, and what does it not hide?
3. Which EVP call actually verifies the tag?
4. Why does `openssl enc` refuse to support GCM?
5. What is the consequence of reusing a nonce under the same key?

## References

- [EVP_EncryptInit and AEAD controls manual page](https://docs.openssl.org/3.0/man3/EVP_EncryptInit/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_CIPHER-GCM overview](https://docs.openssl.org/3.0/man7/EVP_CIPHER-AES/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3, AEAD usage](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [OpenSSL enc command manual page](https://docs.openssl.org/3.0/man1/openssl-enc/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
