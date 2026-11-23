---
title: "Lab: C OpenSSL HMAC with EVP_MAC"
aliases:
  - HMAC in C with EVP_MAC
tags:
  - cryptography
  - c
  - openssl
  - lab
  - mac
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C OpenSSL HMAC with EVP_MAC

> [!info]+ Key idea
>
> HMAC turns a hash function into a keyed message authentication code. In OpenSSL 3.x the EVP_MAC interface is the supported way to compute HMAC, replacing direct use of the older `HMAC()` helper in new code. This lab computes HMAC-SHA256, verifies it with a constant-time comparison, and checks an RFC 4231 test vector.

> [!warning]+ A hash is not a MAC
>
> Appending a secret to a message before hashing, as in $H(m \parallel k)$, is vulnerable to length extension. Use HMAC. See [[Hash-Length-Extension-Attacks]] and [[C-OpenSSL-SHA-256]].

## Lab Title

HMAC-SHA256 Computation and Constant-Time Verification with EVP_MAC

## Objective

You will fetch the HMAC implementation from a provider, pass a key and digest name through `OSSL_PARAM`, compute a tag over a message, verify it with `CRYPTO_memcmp`, and reproduce RFC 4231 test case 2. You will then explain what HMAC proves and what it does not.

## Difficulty

Intermediate. You need the parameter concept from OpenSSL 3.x and the digest knowledge from [[C-OpenSSL-SHA-256]].

## Learning Outcomes

After completing this lab you will be able to:

- Fetch `HMAC` with `EVP_MAC_fetch` and release it with `EVP_MAC_free`.
- Create and free an `EVP_MAC_CTX`.
- Set the key with `OSSL_PARAM_construct_octet_string` and the digest with `OSSL_PARAM_construct_utf8_string`.
- Compute a tag with `EVP_MAC_init`, `EVP_MAC_update`, and `EVP_MAC_final`.
- Compare tags with `CRYPTO_memcmp` instead of `memcmp`.
- Verify the RFC 4231 HMAC-SHA256 vector for key `key` and message `The quick brown fox jumps over the lazy dog`.

## Prerequisites

- [[HMAC]] and [[Message-Authentication-Codes]] from Module 4.
- [[Timing-Safe-Comparison]] from Module 4.
- [[C-OpenSSL-SHA-256]] from this category.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL headers and libcrypto | EVP_MAC API | 3.x |
| `pkg-config` | Link flags | 0.29+ |
| Python 3 | Independent vector check | 3.11+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/hmac
cd ~/crypto-labs/c/hmac
pkg-config --modversion openssl
```

No files are created by the program. Keys and tags stay in memory. The RFC 4231 key is a public test value, so printing it is harmless here; do not print real keys.

## Initial State

Empty directory. You will create `hmac_demo.c`. The test vector comes from RFC 4231 test case 2: HMAC-SHA256 with key `key` and data `The quick brown fox jumps over the lazy dog` yields `f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8`. This value was checked with Python `hmac` during preparation.

## Step-by-Step Procedure

1. Fetch the HMAC implementation with a default provider.
2. Create a MAC context and set the digest to SHA256 with an `OSSL_PARAM` array.
3. Set the key in the same parameter array.
4. Initialise, update with the test message, finalise, and print the tag.
5. Compare the tag with the expected hexadecimal bytes using `CRYPTO_memcmp`.
6. Modify one byte of the message and confirm verification fails.
7. Free the context and the MAC algorithm object.

## Commands and Code

Save as `hmac_demo.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <openssl/evp.h>
#include <openssl/crypto.h>
#include <openssl/err.h>
#include <openssl/core_names.h>

#define MAC_LEN 32

static int hex_to_bytes(const char *hex, uint8_t *out, size_t out_len)
{
    if (strlen(hex) != out_len * 2) return 0;
    for (size_t i = 0; i < out_len; i++) {
        unsigned int byte = 0;
        if (sscanf(hex + 2 * i, "%2x", &byte) != 1) return 0;
        out[i] = (uint8_t)byte;
    }
    return 1;
}

static void print_hex(const char *label, const uint8_t *buf, size_t len)
{
    printf("%s: ", label);
    for (size_t i = 0; i < len; i++) printf("%02x", buf[i]);
    putchar('\n');
}

static int hmac_sha256(const uint8_t *key, size_t key_len,
                       const uint8_t *msg, size_t msg_len,
                       uint8_t *tag, size_t *tag_len)
{
    EVP_MAC *mac = NULL;
    EVP_MAC_CTX *ctx = NULL;
    OSSL_PARAM params[3];
    size_t len = 0;
    int ok = 0;

    mac = EVP_MAC_fetch(NULL, "HMAC", NULL);
    if (mac == NULL) goto done;
    ctx = EVP_MAC_CTX_new(mac);
    if (ctx == NULL) goto done;

    params[0] = OSSL_PARAM_construct_utf8_string(OSSL_MAC_PARAM_DIGEST,
                                                  "SHA256", 0);
    params[1] = OSSL_PARAM_construct_octet_string(OSSL_MAC_PARAM_KEY,
                                                   (void *)key, key_len);
    params[2] = OSSL_PARAM_construct_end();

    if (EVP_MAC_init(ctx, NULL, 0, params) != 1) goto done;
    if (EVP_MAC_update(ctx, msg, msg_len) != 1) goto done;
    if (EVP_MAC_final(ctx, tag, &len, MAC_LEN) != 1) goto done;
    ok = (len == MAC_LEN);
    if (ok && tag_len != NULL) *tag_len = len;

done:
    if (!ok) ERR_print_errors_fp(stderr);
    EVP_MAC_CTX_free(ctx);
    EVP_MAC_free(mac);
    return ok;
}

int main(void)
{
    const uint8_t key[] = "key";
    const uint8_t msg[] =
        "The quick brown fox jumps over the lazy dog";
    const char *expected_hex =
        "f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8";
    uint8_t tag[MAC_LEN], expected[MAC_LEN];
    size_t tag_len = 0;

    if (!hex_to_bytes(expected_hex, expected, MAC_LEN)) {
        fprintf(stderr, "bad expected vector\n");
        return 1;
    }
    if (!hmac_sha256(key, sizeof(key) - 1, msg, sizeof(msg) - 1,
                     tag, &tag_len)) {
        return 1;
    }

    print_hex("computed tag", tag, tag_len);
    print_hex("expected tag", expected, MAC_LEN);

    if (CRYPTO_memcmp(tag, expected, MAC_LEN) == 0) {
        printf("RFC 4231 vector verified\n");
    } else {
        printf("RFC 4231 vector FAILED\n");
        return 1;
    }

    uint8_t changed[MAC_LEN];
    if (!hmac_sha256(key, sizeof(key) - 1,
                     (const uint8_t *)"different message", 17,
                     changed, NULL)) {
        return 1;
    }
    printf("different message produces same tag? %s\n",
           CRYPTO_memcmp(tag, changed, MAC_LEN) == 0 ? "yes" : "no");

    uint8_t cleanse_buf[MAC_LEN];
    memcpy(cleanse_buf, tag, MAC_LEN);
    OPENSSL_cleanse(cleanse_buf, sizeof(cleanse_buf));

    return 0;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 hmac_demo.c -o hmac_demo \
    $(pkg-config --cflags --libs openssl)
./hmac_demo
python3 -c "import hmac,hashlib; print(hmac.new(b'key', b'The quick brown fox jumps over the lazy dog', hashlib.sha256).hexdigest())"
```

The `OSSL_PARAM` array is a name-typed-value triple used throughout OpenSSL 3.x. `OSSL_PARAM_construct_end` terminates the array. Passing `NULL` as the key argument to `EVP_MAC_init` works because the key is supplied in the parameter array instead. The digest name is a UTF-8 string, while the key is an octet string, which is the generic term for arbitrary bytes.

## Expected Output

Illustrative output using the RFC 4231 vector, which was verified with Python during preparation:

```text
computed tag: f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
expected tag: f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
RFC 4231 vector verified
different message produces same tag? no
```

Run the program to confirm. If the computed tag differs, the most likely cause is an extra NUL byte from using `sizeof(msg)` instead of `sizeof(msg) - 1`.

## Technical Explanation

HMAC is defined as

\[ \text{HMAC}_K(m) = H\big((K' \oplus opad) \parallel H((K' \oplus ipad) \parallel m)\big) \]

where $K'$ is the key padded or hashed to the block length, and `ipad` and `opad` are fixed byte patterns. The nested structure gives HMAC two important properties. It resists length extension because the outer hash processes an inner digest rather than the message directly. It also remains secure when the underlying hash has some structural weaknesses, because the security proof treats the compression function as a black box.

The EVP_MAC API separates the algorithm object from the context. `EVP_MAC_fetch` asks the provider for an implementation named `HMAC`; `EVP_MAC_CTX_new` creates a context holding the key and state. Fetching once and reusing the context for multiple messages with different keys is possible by calling `EVP_MAC_init` again with new parameters.

`CRYPTO_memcmp` compares two byte strings in time that does not depend on the position of the first difference. Plain `memcmp` often returns early, and that timing difference can leak a valid tag one byte at a time in a remote verification oracle. This is a real class of attack; see [[Timing-Safe-Comparison]] and [[Timing-Safe-Comparison-Failures]].

## Mathematical Explanation

For HMAC-SHA256 the block size is 512 bits (64 bytes) and the output is 256 bits (32 bytes). If the key is longer than 64 bytes it is hashed down to 32 bytes and zero-padded. The inner key $K' \oplus ipad$ and outer key $K' \oplus opad$ are derived from the same key but differ in every byte position.

The security bound for HMAC is roughly $2^n$ for forgery with a random $n$-bit tag, reduced by birthday effects on the inner hash to about $2^{n/2}$ in the generic analysis. With SHA-256 this remains far beyond practical attack. HMAC does not provide confidentiality: the message is sent in the clear alongside the tag.

A MAC proves that a holder of the key produced the tag for this message. It does not prove which holder, because any party with the key can produce tags. That distinction matters when deciding between HMAC and digital signatures; see [[MAC-vs-Digital-Signature]].

## Security Analysis

The main implementation risks are key handling and comparison. The key should come from secure randomness or a KDF, not from a password directly. For password-based integrity, derive a key with PBKDF2 or Argon2id and an appropriate salt; see [[PBKDF2]] and [[Argon2id]].

Tag truncation is sometimes used to reduce bandwidth. Truncating a 32-byte HMAC to 16 bytes gives a forgery probability near $2^{-128}$, which is usually acceptable; truncating to 8 bytes gives $2^{-64}$ and deserves careful analysis. Always compare exactly the number of bytes you intend to trust.

The CLI equivalent is `openssl dgst -sha256 -mac HMAC -macopt key:...`, described in [[OpenSSL-HMAC]]. Note that passing a key on a command line exposes it to process listings; use `-macopt hexkey:` or a file-based mechanism and be aware of shell history.

## Verification

Verify the following:

- The computed tag equals the RFC 4231 expected value byte for byte.
- Changing one message byte changes the tag completely.
- Changing the key changes the tag completely.
- Python's `hmac` module produces the same tag.
- The CLI produces the same tag:

```bash
printf 'The quick brown fox jumps over the lazy dog' | \
  openssl dgst -sha256 -mac HMAC -macopt key:key
```

Note that `printf` without a trailing newline is essential; `echo` would add one.

## Common Errors

- Including the NUL byte in the key or message by using `sizeof` on a string literal.
- Using `memcmp` to verify a tag received from an untrusted party.
- Forgetting `OSSL_PARAM_construct_end`, which leads to reading past the parameter array.
- Fetching `HMAC` but forgetting to free the `EVP_MAC` object, causing a small leak.
- Assuming HMAC encrypts the message. It does not.

## Troubleshooting

If `EVP_MAC_fetch` returns NULL, check that the default provider is loaded and that the OpenSSL build includes HMAC. Print the error queue for the exact reason.

If the tag length is not 32, confirm that `OSSL_MAC_PARAM_DIGEST` is `SHA256` and that no provider override selects a different digest.

## Cleanup

```bash
rm -f hmac_demo
```

No key files were written. If you adapt the code to real keys, cleanse the key buffer and the tag containing secret-derived material with `OPENSSL_cleanse`.

## Knowledge Check

1. What does HMAC add to a hash function?
2. Why is $H(k \parallel m)$ insecure?
3. Why must tag verification use `CRYPTO_memcmp`?
4. What does a valid HMAC prove, and what does it not prove?
5. What is the role of `OSSL_PARAM_construct_end`?

## References

- [EVP_MAC manual page](https://docs.openssl.org/3.0/man3/EVP_MAC/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_MAC-HMAC parameters](https://docs.openssl.org/3.0/man7/EVP_MAC-HMAC/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF, 1997. Accessed 2026-11-24.
- [RFC 4231: Identifiers and Test Vectors for HMAC-SHA-224, -256, -384 and -512](https://www.rfc-editor.org/rfc/rfc4231) — IETF, 2005. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — NIST, 2008. Accessed 2026-11-24.
