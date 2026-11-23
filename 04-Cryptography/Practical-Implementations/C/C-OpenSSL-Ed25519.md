---
title: "Lab: C OpenSSL Ed25519 Signatures"
aliases:
  - Ed25519 in C
tags:
  - cryptography
  - c
  - openssl
  - lab
  - signatures
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C OpenSSL Ed25519 Signatures

> [!info]+ Key idea
>
> Ed25519 is an elliptic-curve signature scheme using twisted Edwards curve Curve25519 and the EdDSA construction. It has 32-byte public keys, 32-byte private keys, and 64-byte signatures, and it signs the raw message without a caller-supplied prehash. This lab generates a key, signs a message, verifies it, and rejects a modified signature.

> [!tip]+ Prefer Ed25519 for new signatures
>
> Ed25519 is fast, has small keys, and avoids the nonce-management hazards of ECDSA. See [[Ed25519]], [[EdDSA]], and [[ECDSA]] for the design comparison.

## Lab Title

One-Shot Ed25519 Signing and Verification with EVP_PKEY

## Objective

You will generate an Ed25519 key pair through the EVP provider interface, sign a message with `EVP_PKEY_sign`, verify it with `EVP_PKEY_verify`, and confirm that any change to the message or signature causes verification to fail. You will also explain why no digest parameter is passed.

## Difficulty

Intermediate. You need the EVP_PKEY pattern from [[C-OpenSSL-RSA]] and the concept of digital signatures from [[Digital-Signature-Fundamentals]].

## Learning Outcomes

After completing this lab you will be able to:

- Generate an Ed25519 key with `EVP_PKEY_CTX_new_from_name` and `EVP_PKEY_keygen`.
- Sign a raw message with `EVP_PKEY_sign` without a prehash.
- Verify a signature with `EVP_PKEY_verify` and interpret its return value.
- State the key and signature sizes.
- Explain why Ed25519 is deterministic in nonce generation and why that removes a class of ECDSA failures.
- Explain the difference between signing a message and encrypting one.

## Prerequisites

- [[Ed25519]], [[EdDSA]], and [[Curve25519]] from Module 3.
- [[Digital-Signatures]] from Module 3.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL headers and libcrypto | EVP_PKEY API | 3.x |
| `pkg-config` | Link flags | 0.29+ |
| Python 3 | Independent check | 3.11+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/ed25519
cd ~/crypto-labs/c/ed25519
pkg-config --modversion openssl
```

The program writes no files. All keys and signatures stay in memory. If you extend the lab to persist keys, apply the file-permission and cleanup practices from [[C-OpenSSL-RSA]].

## Initial State

Empty directory. You will create `ed25519_demo.c`. The message is an invented string. The key is generated freshly on every run, so all signatures differ.

## Step-by-Step Procedure

1. Generate an Ed25519 key using the keytype name `ED25519`.
2. Print the key type and sizes.
3. Determine the signature length with a NULL output call.
4. Sign the message and print the 64-byte signature in hexadecimal.
5. Verify the signature with the public part of the same key.
6. Modify one byte of the message and confirm verification fails.
7. Modify one byte of the signature and confirm verification fails.
8. Confirm that no digest parameter is supplied anywhere in the code.

## Commands and Code

Save as `ed25519_demo.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <openssl/evp.h>
#include <openssl/err.h>

static EVP_PKEY *generate_ed25519_key(void)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_name(NULL, "ED25519", NULL);
    EVP_PKEY *pkey = NULL;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_keygen_init(ctx) <= 0) goto done;
    if (EVP_PKEY_keygen(ctx, &pkey) <= 0) goto done;

done:
    if (pkey == NULL) ERR_print_errors_fp(stderr);
    EVP_PKEY_CTX_free(ctx);
    return pkey;
}

static int sign_message(EVP_PKEY *pkey, const uint8_t *msg, size_t msg_len,
                        uint8_t **sig, size_t *sig_len)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_pkey(NULL, pkey, NULL);
    size_t len = 0;
    int ok = 0;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_sign_init(ctx) <= 0) goto done;
    if (EVP_PKEY_sign(ctx, NULL, &len, msg, msg_len) <= 0) goto done;
    *sig = OPENSSL_malloc(len);
    if (*sig == NULL) goto done;
    if (EVP_PKEY_sign(ctx, *sig, &len, msg, msg_len) <= 0) goto done;
    *sig_len = len;
    ok = 1;

done:
    if (!ok) ERR_print_errors_fp(stderr);
    EVP_PKEY_CTX_free(ctx);
    return ok;
}

static int verify_message(EVP_PKEY *pkey, const uint8_t *msg, size_t msg_len,
                          const uint8_t *sig, size_t sig_len)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_pkey(NULL, pkey, NULL);
    int rc = -1;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_verify_init(ctx) <= 0) goto done;
    rc = EVP_PKEY_verify(ctx, sig, sig_len, msg, msg_len);
    if (rc < 0) ERR_print_errors_fp(stderr);

done:
    EVP_PKEY_CTX_free(ctx);
    return rc;
}

static void print_hex(const char *label, const uint8_t *buf, size_t len)
{
    printf("%s (%zu bytes): ", label, len);
    for (size_t i = 0; i < len; i++) printf("%02X", buf[i]);
    putchar('\n');
}

int main(void)
{
    const uint8_t msg[] = "lab message for ed25519";
    uint8_t *sig = NULL;
    size_t sig_len = 0;
    int status = 1;

    EVP_PKEY *pkey = generate_ed25519_key();
    if (pkey == NULL) goto cleanup;
    printf("key type: %s, bits: %d\n",
           EVP_PKEY_get0_type_name(pkey), EVP_PKEY_get_bits(pkey));

    if (!sign_message(pkey, msg, sizeof(msg) - 1, &sig, &sig_len)) goto cleanup;
    print_hex("signature", sig, sig_len);

    int rc = verify_message(pkey, msg, sizeof(msg) - 1, sig, sig_len);
    printf("valid signature accepted? %s\n", rc == 1 ? "yes" : "no");
    if (rc != 1) goto cleanup;

    rc = verify_message(pkey, (const uint8_t *)"different message", 17,
                        sig, sig_len);
    printf("different message rejected? %s\n", rc == 0 ? "yes" : "no");

    uint8_t *bad = OPENSSL_malloc(sig_len);
    if (bad == NULL) goto cleanup;
    memcpy(bad, sig, sig_len);
    bad[0] ^= 1u;
    rc = verify_message(pkey, msg, sizeof(msg) - 1, bad, sig_len);
    printf("tampered signature rejected? %s\n", rc == 0 ? "yes" : "no");
    OPENSSL_free(bad);

    status = 0;

cleanup:
    OPENSSL_free(sig);
    EVP_PKEY_free(pkey);
    return status;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 ed25519_demo.c -o ed25519_demo \
    $(pkg-config --cflags --libs openssl)
./ed25519_demo
```

`EVP_PKEY_get0_type_name` returns a pointer owned by the key object; do not free it. `EVP_PKEY_verify` returns 1 for a valid signature, 0 for an invalid signature, and a negative value for an internal error. Treating all non-1 values as rejection is acceptable for most protocols, but printing the error queue for negative values helps debugging.

## Expected Output

Illustrative output. The key and signature are random and differ on every run:

```text
key type: ED25519, bits: 256
signature (64 bytes): XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
valid signature accepted? yes
different message rejected? yes
tampered signature rejected? yes
```

Fill in the real signature from your run. Never invent a signature value as a test vector; Ed25519 signatures are randomised by the private key and encoding, so no single fixed answer applies to a freshly generated key.

## Technical Explanation

Ed25519 is an instance of EdDSA over the twisted Edwards curve $-x^2 + y^2 = 1 + d x^2 y^2$ defined over the prime field $p = 2^{255} - 19$. A private key is 32 bytes of random seed. The public key is derived by hashing the seed, clamping the result, multiplying the curve base point, and encoding the resulting point in 32 bytes.

Signing hashes the private seed to derive a deterministic nonce, computes a challenge hash over the nonce commitment, public key, and message, and produces a 64-byte signature consisting of the encoded commitment and a scalar. Because the nonce is derived deterministically from the message and key, there is no random nonce to mismanage. This removes the catastrophic failures that affected poorly implemented ECDSA, where a repeated nonce leaks the private key.

Verification checks the signature equation using only the public key. It does not need the private key and does not reveal anything about it. The API passes the raw message to both sign and verify; Ed25519 internally performs the necessary hashing. Attempting to set a digest parameter would produce an error because the Ed25519 implementation declares an empty mandatory digest.

## Mathematical Explanation

Let $B$ be the base point of order $l$, $a$ the clamped secret scalar, and $A = aB$ the public key. The signature on message $M$ is $(R, S)$ where

\[ R = rB, \quad h = H(R \parallel A \parallel M), \quad S = (r + h a) \bmod l \]

and $r$ is derived deterministically from the hash of the private seed and the message. Verification checks

\[ S B = R + h A \]

using the encoded points and scalars. The equation holds for a genuine signature because substituting $S$ gives $(r + ha)B = rB + h(aB) = R + hA$.

The curve has order slightly larger than $2^{252}$, giving about 128 bits of security against the best known attacks. The 64-byte signature packs a 32-byte encoded point and a 32-byte scalar. Public and private keys are both 32 bytes, which makes Ed25519 attractive for constrained environments.

## Security Analysis

Ed25519 provides strong security with small parameters and deterministic nonce generation. Its main implementation pitfalls are using a non-canonical public key, failing to check that decoded points are valid, and using the private seed incorrectly. OpenSSL's provider implementation performs the required checks, which is a good reason to use it rather than writing curve arithmetic yourself.

Signatures are not encryption. A signature proves that the key holder signed the message; the message itself is visible. For confidentiality combine a signature with encryption, as in signed-and-encrypted protocols, or use an authenticated cipher when a shared key exists.

Key management still matters. A 32-byte seed must be generated with `RAND_priv_bytes` and stored securely. If the seed leaks, an attacker can sign indefinitely. The lab generates the key in memory and discards it; production systems should consider secure storage or hardware; see `Practical-Implementations/Key-Management/`.

## Verification

Verify the following locally:

- The key type is ED25519 and the signature is exactly 64 bytes.
- The original signature verifies successfully.
- Changing one message byte makes verification return 0.
- Changing one signature byte makes verification return 0.
- CLI cross-check: write the key to a PEM file and use `openssl pkeyutl -sign -rawin -inkey key.pem` and `openssl pkeyutl -verify -rawin -pubin -inkey pub.pem -sigfile sig.bin`; see [[OpenSSL-Digital-Signatures]].

The CLI cross-check is valuable because it proves your C code uses the same message encoding as the reference implementation.

## Common Errors

- Passing a digest to `EVP_DigestSignInit` for Ed25519. Ed25519 requires no prehash; use `EVP_PKEY_sign` on the raw message.
- Using `sizeof(msg)` instead of `sizeof(msg) - 1`, which signs an extra NUL byte. Verification with any other tool will then fail.
- Treating a negative return from `EVP_PKEY_verify` as a valid signature.
- Assuming the signature is a fixed test vector. It is tied to the randomly generated key.
- Freeing the string returned by `EVP_PKEY_get0_type_name`. It is borrowed, not owned.

## Troubleshooting

If `EVP_PKEY_sign_init` fails, check the error queue. A common cause is selecting an algorithm name with different case; use the exact name `ED25519`.

If verification fails for the original signature, print both message lengths in hexadecimal and confirm the sign and verify calls use identical byte counts. An off-by-one on the NUL byte is the usual cause.

## Cleanup

```bash
rm -f ed25519_demo
```

No PEM files were created in this lab. If you added them for the CLI cross-check, delete them as well.

## Knowledge Check

1. What are the key and signature sizes in Ed25519?
2. Why does Ed25519 not need a caller-supplied digest?
3. How does deterministic nonce generation remove an ECDSA failure mode?
4. What do the return values 1, 0, and negative mean for `EVP_PKEY_verify`?
5. Does a signature provide confidentiality? Explain.

## References

- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [EVP_PKEY-ED25519 overview](https://docs.openssl.org/3.0/man7/EVP_PKEY-ED25519/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_PKEY_sign manual page](https://docs.openssl.org/3.0/man3/EVP_PKEY_sign/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
