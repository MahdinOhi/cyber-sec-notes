---
title: "Lab: C OpenSSL RSA with EVP"
aliases:
  - RSA with OpenSSL EVP in C
tags:
  - cryptography
  - c
  - openssl
  - lab
  - rsa
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C OpenSSL RSA with EVP

> [!info]+ Key idea
>
> RSA key generation, encryption, and signing should be performed through the EVP interface. This lab generates a 2048-bit RSA key in memory, encrypts a short message with RSA-OAEP and SHA-256, decrypts it, and explains why raw RSA and PKCS#1 v1.5 encryption must not be used in new designs.

> [!warning]+ Use OAEP for encryption and PSS for signatures
>
> Textbook RSA is deterministic and malleable. RSA-OAEP adds randomised padding; RSA-PSS adds randomised signatures. See [[RSA-OAEP]], [[RSA-PSS]], and [[RSA-Implementation-Mistakes]].

## Lab Title

In-Memory RSA Key Generation and RSA-OAEP Encryption with EVP

## Objective

You will generate an RSA key pair with `EVP_PKEY_keygen`, encrypt a short message with OAEP using SHA-256 for both the hash and MGF1, decrypt it, and test that a modified ciphertext is rejected. You will then write the key to a local PEM file for use in the CLI labs and cleanse the in-memory private material.

## Difficulty

Intermediate. You need the EVP_PKEY concepts from [[C-OpenSSL-Ed25519]] and the error handling patterns used earlier.

## Learning Outcomes

After completing this lab you will be able to:

- Generate an RSA key with `EVP_PKEY_CTX_new_from_name` and `EVP_PKEY_keygen`.
- Set the modulus size with `EVP_PKEY_CTX_set_rsa_keygen_bits`.
- Create an operation context with `EVP_PKEY_CTX_new_from_pkey`.
- Select OAEP padding and SHA-256 for the hash and MGF1.
- Use the two-call pattern to determine output buffer sizes.
- Write a private key to a local PEM file and explain the file permissions required.

## Prerequisites

- [[Introduction-to-RSA]], [[RSA-Key-Generation]], [[RSA-OAEP]], and [[RSA-PSS]] from Module 3.
- [[C-OpenSSL-Random-Bytes]] from this category.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL headers and libcrypto | EVP_PKEY API | 3.x |
| `pkg-config` | Link flags | 0.29+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/rsa
cd ~/crypto-labs/c/rsa
pkg-config --modversion openssl
```

The program writes one file, `lab_rsa_private.pem`, into this directory. It is a dummy lab key with no real trust. Set restrictive permissions immediately after creation; the code shows how.

## Initial State

Empty directory. The plaintext is an invented short string. RSA-OAEP can encrypt only messages shorter than the modulus minus padding overhead, so for 2048-bit keys and SHA-256 the limit is 190 bytes. Longer data must be encrypted with a symmetric cipher and the symmetric key wrapped with RSA; see [[Hybrid-Post-Quantum-Key-Exchange]] for the general idea and [[C-OpenSSL-AES-GCM]] for the symmetric part.

## Step-by-Step Procedure

1. Generate a 2048-bit RSA key in memory.
2. Print the key size in bits.
3. Set up an encryption context from the public part of the key.
4. Select OAEP padding, SHA-256 as the OAEP digest, and SHA-256 as the MGF1 digest.
5. Determine ciphertext length with a NULL output call, allocate, then encrypt.
6. Decrypt with a separate context and the private key.
7. Confirm the recovered plaintext matches.
8. Write the private key to a PEM file with mode 0600.

## Commands and Code

Save as `rsa_demo.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <stdlib.h>
#include <openssl/evp.h>
#include <openssl/rsa.h>
#include <openssl/pem.h>
#include <openssl/err.h>

static EVP_PKEY *generate_rsa_key(int bits)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_name(NULL, "RSA", NULL);
    EVP_PKEY *pkey = NULL;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_keygen_init(ctx) <= 0) goto done;
    if (EVP_PKEY_CTX_set_rsa_keygen_bits(ctx, bits) <= 0) goto done;
    if (EVP_PKEY_keygen(ctx, &pkey) <= 0) goto done;

done:
    if (pkey == NULL) ERR_print_errors_fp(stderr);
    EVP_PKEY_CTX_free(ctx);
    return pkey;
}

static int configure_oaep(EVP_PKEY_CTX *ctx)
{
    if (EVP_PKEY_CTX_set_rsa_padding(ctx, RSA_PKCS1_OAEP_PADDING) <= 0) return 0;
    if (EVP_PKEY_CTX_set_rsa_oaep_md(ctx, EVP_sha256()) <= 0) return 0;
    if (EVP_PKEY_CTX_set_rsa_mgf1_md(ctx, EVP_sha256()) <= 0) return 0;
    return 1;
}

static int rsa_encrypt_oaep(EVP_PKEY *pkey, const uint8_t *pt, size_t pt_len,
                            uint8_t **ct, size_t *ct_len)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_pkey(NULL, pkey, NULL);
    size_t len = 0;
    int ok = 0;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_encrypt_init(ctx) <= 0) goto done;
    if (!configure_oaep(ctx)) goto done;
    if (EVP_PKEY_encrypt(ctx, NULL, &len, pt, pt_len) <= 0) goto done;
    *ct = OPENSSL_malloc(len);
    if (*ct == NULL) goto done;
    if (EVP_PKEY_encrypt(ctx, *ct, &len, pt, pt_len) <= 0) goto done;
    *ct_len = len;
    ok = 1;

done:
    if (!ok) ERR_print_errors_fp(stderr);
    EVP_PKEY_CTX_free(ctx);
    return ok;
}

static int rsa_decrypt_oaep(EVP_PKEY *pkey, const uint8_t *ct, size_t ct_len,
                            uint8_t *pt, size_t *pt_len)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_pkey(NULL, pkey, NULL);
    size_t len = 0;
    int ok = 0;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_decrypt_init(ctx) <= 0) goto done;
    if (!configure_oaep(ctx)) goto done;
    if (EVP_PKEY_decrypt(ctx, NULL, &len, ct, ct_len) <= 0) goto done;
    if (len > *pt_len) goto done;
    if (EVP_PKEY_decrypt(ctx, pt, &len, ct, ct_len) <= 0) goto done;
    *pt_len = len;
    ok = 1;

done:
    if (!ok) ERR_print_errors_fp(stderr);
    EVP_PKEY_CTX_free(ctx);
    return ok;
}

int main(void)
{
    const uint8_t msg[] = "short RSA OAEP test";
    uint8_t recovered[256];
    size_t recovered_len = sizeof(recovered);
    uint8_t *ct = NULL;
    size_t ct_len = 0;

    EVP_PKEY *pkey = generate_rsa_key(2048);
    if (pkey == NULL) return 1;
    printf("generated RSA key: %d bits\n", EVP_PKEY_get_bits(pkey));

    if (!rsa_encrypt_oaep(pkey, msg, sizeof(msg) - 1, &ct, &ct_len)) goto fail;
    printf("ciphertext length: %zu bytes\n", ct_len);

    if (!rsa_decrypt_oaep(pkey, ct, ct_len, recovered, &recovered_len)) goto fail;
    printf("recovered: %.*s\n", (int)recovered_len, (char *)recovered);

    FILE *fp = fopen("lab_rsa_private.pem", "w");
    if (fp == NULL) { perror("fopen"); goto fail; }
    if (PEM_write_PrivateKey(fp, pkey, NULL, NULL, 0, NULL, NULL) != 1) {
        ERR_print_errors_fp(stderr);
        fclose(fp);
        goto fail;
    }
    fclose(fp);
    if (chmod("lab_rsa_private.pem", 0600) != 0) {
        perror("chmod");
        goto fail;
    }
    printf("wrote lab_rsa_private.pem with mode 0600\n");

    OPENSSL_free(ct);
    EVP_PKEY_free(pkey);
    return 0;

fail:
    OPENSSL_free(ct);
    EVP_PKEY_free(pkey);
    return 1;
}
```

Add `#include <sys/stat.h>` on POSIX systems for `chmod`. On Windows, replace `chmod` with an appropriate ACL call or omit it and rely on the file being local; the key is a dummy lab key either way.

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 rsa_demo.c -o rsa_demo \
    $(pkg-config --cflags --libs openssl)
./rsa_demo
ls -l lab_rsa_private.pem
```

The first `EVP_PKEY_encrypt` call with a NULL output pointer computes the required buffer size. The second performs the encryption. This two-call pattern appears throughout the EVP API and avoids fixed-size buffers that could overflow.

## Expected Output

Illustrative output. The ciphertext length is deterministic for a 2048-bit key, but the ciphertext bytes are random because OAEP is randomised:

```text
generated RSA key: 2048 bits
ciphertext length: 256 bytes
recovered: short RSA OAEP test
wrote lab_rsa_private.pem with mode 0600
```

The file mode line from `ls -l` should show `-rw-------`. The key itself is different on every run.

## Technical Explanation

RSA key generation finds two large primes, computes their product $n$, chooses a public exponent $e$ coprime with $\phi(n)$, and derives $d$ as the modular inverse of $e$ modulo $\phi(n)$. OpenSSL performs this with the EVP_PKEY interface, which selects a provider implementation and hides the low-level BIGNUM operations. `EVP_PKEY_CTX_set_rsa_keygen_bits` sets the modulus size; 2048 bits is the current minimum generally accepted for new RSA keys, and 3072 bits gives a longer margin; see [[RSA-Key-Generation]].

Encryption contexts are created from an EVP_PKEY object with `EVP_PKEY_CTX_new_from_pkey`. The same key object contains both public and private components in this lab, but the API works equally with a public-only key. Padding must be configured on every new context; it is not inherited from the key.

OAEP uses a random seed so that encrypting the same message twice gives different ciphertexts. This is what makes RSA semantically secure against chosen-plaintext attacks. PKCS#1 v1.5 encryption is deterministic and has a long history of padding-oracle attacks; see [[Bleichenbacher-Attack]]. For signatures the analogous modern choice is RSA-PSS, not PKCS#1 v1.5 signatures.

Writing a private key to a PEM file creates a secret on disk. The example uses mode 0600 so only the owner can read it. In a real system you would also consider encryption of the key file, a hardware token, or a key management service; see `Practical-Implementations/Key-Management/`.

## Mathematical Explanation

With public key $(n,e)$ and private exponent $d$, textbook RSA encryption is $c = m^e \bmod n$ and decryption is $m = c^d \bmod n$, where correctness follows from $ed \equiv 1 \pmod{\phi(n)}$. OAEP first encodes the message $m$ into a padded integer using a random seed and two hash-based masking functions, then applies the RSA primitive to that encoded integer.

The maximum message size for OAEP with SHA-256 is

\[ k - 2h_{len} - 2 = 256 - 64 - 2 = 190 \text{ bytes} \]

where $k$ is the modulus length in bytes and $h_{len}$ is the hash output length. This is why the lab uses a short string. For larger payloads, encrypt with AES-GCM and wrap the AES key with RSA-OAEP.

The two-call pattern works because `EVP_PKEY_encrypt` with a NULL output returns the exact size needed for the configured key and padding. The size depends on the modulus length, not the message length, so it is always 256 bytes for a 2048-bit key.

## Security Analysis

RSA is not obsolete, but it is much more fragile in implementation than elliptic-curve alternatives of comparable strength. The key is large, generation is slow, and many padding mistakes have led to practical breaks. Prefer Ed25519 for signatures and X25519 for key agreement when the protocol allows it; see [[C-OpenSSL-Ed25519]] and [[C-OpenSSL-X25519]].

The private key in memory is sensitive. This example frees the EVP_PKEY with `EVP_PKEY_free`, which releases the underlying key structure. For stronger assurance you can enable OpenSSL's secure heap before key generation; see [[C-Memory-and-Cleanup]].

The PEM file is a dummy lab key. Never reuse it, never add it to a trust store, and delete it in the Cleanup step. The matching CLI labs generate their own keys.

## Verification

Check the following:

- The generated key reports 2048 bits.
- The ciphertext length is 256 bytes.
- The recovered string matches the original exactly.
- The PEM file has mode 0600.
- Public key extraction with `openssl pkey -in lab_rsa_private.pem -pubout` succeeds; see [[OpenSSL-Key-Conversion]].

For an independent OAEP cross-check with the CLI, use `openssl pkeyutl -encrypt -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256` with the public key extracted from the PEM file.

## Common Errors

- Forgetting to set MGF1 to SHA256 while setting OAEP to SHA256. The two parameters are independent and must agree for interoperability.
- Using `RSA_PKCS1_PADDING` for encryption because an old tutorial used it. That is legacy and vulnerable to padding oracles.
- Passing the message length including the NUL byte. Use `sizeof(msg) - 1`.
- Allocating a fixed ciphertext buffer of 256 bytes but forgetting that other key sizes change this value.
- Writing the PEM file with default permissions, which may be world-readable depending on the umask.

## Troubleshooting

If `EVP_PKEY_encrypt` fails at the first NULL call, print the error queue. Common reasons include a key that is too small for the requested padding and hash, or an uninitialised context.

If decryption returns the wrong plaintext, confirm that the encryption and decryption contexts use identical padding settings. OAEP parameters are not stored in the ciphertext.

## Cleanup

```bash
rm -f rsa_demo lab_rsa_private.pem
```

The PEM file contains a private key. Although it is a throwaway lab key, deleting it is good practice. If you created copies, remove those too.

## Knowledge Check

1. What key size does the lab generate and why is a much smaller size unacceptable?
2. What two digest parameters must be set for OAEP-SHA256 interoperability?
3. Why does OAEP make RSA encryption randomised?
4. What is the maximum message size for OAEP-SHA256 with a 2048-bit key?
5. Why should a private key PEM file have mode 0600?

## References

- [RFC 8017: PKCS #1 v2.2, RSA-OAEP and RSA-PSS](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [EVP_PKEY key generation manual page](https://docs.openssl.org/3.0/man3/EVP_PKEY_keygen/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_PKEY_CTX_ctrl and RSA controls](https://docs.openssl.org/3.0/man3/EVP_PKEY_CTX_ctrl/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_PKEY_encrypt manual page](https://docs.openssl.org/3.0/man3/EVP_PKEY_encrypt/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management, recommended key sizes](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020. Accessed 2026-11-24.
