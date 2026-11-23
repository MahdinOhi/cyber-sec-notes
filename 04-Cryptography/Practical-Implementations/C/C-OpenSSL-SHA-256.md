---
title: "Lab: C OpenSSL SHA-256 with EVP"
aliases:
  - SHA-256 in C with EVP
tags:
  - cryptography
  - c
  - openssl
  - lab
  - hashing
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C OpenSSL SHA-256 with EVP

> [!info]+ Key idea
>
> SHA-256 produces a fixed 32-byte digest from arbitrary input. The EVP digest interface supports both one-shot hashing and streaming updates, which is essential for files larger than memory. This lab verifies the FIPS 180-4 vector for `abc`, hashes a file in chunks, and explains why a hash alone does not authenticate data.

> [!tip]+ Verify with an independent tool
>
> Compare your C output with `openssl dgst -sha256` and Python `hashlib`. Agreement across independent implementations is the minimum standard for a test vector.

## Lab Title

One-Shot and Streaming SHA-256 with the EVP Digest API

## Objective

You will compute SHA-256 with `EVP_Digest` in one call, then with `EVP_DigestInit_ex`, `EVP_DigestUpdate`, and `EVP_DigestFinal_ex` over a file read in chunks. You will check the official `abc` vector, produce a hex digest, and explain the security properties that SHA-256 provides and does not provide.

## Difficulty

Beginner to intermediate. You need file I/O in C and the EVP pattern from earlier labs.

## Learning Outcomes

After completing this lab you will be able to:

- Call `EVP_Digest` for a one-shot hash and check the digest length.
- Use the streaming EVP digest API on a file of unknown size.
- Convert raw digest bytes to a lowercase hexadecimal string.
- Verify the FIPS 180-4 vector for the string `abc`.
- Explain preimage, second-preimage, and collision resistance for SHA-256.
- Explain why an unkeyed hash cannot provide authenticity; see [[HMAC]] and [[C-OpenSSL-HMAC]].

## Prerequisites

- [[SHA-2]], [[SHA-2-Variants]], and [[Hash-Properties]] from Module 4.
- Basic C file I/O: `fopen`, `fread`, `fclose`.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL headers and libcrypto | EVP digest API | 3.x |
| `pkg-config` | Link flags | 0.29+ |
| Python 3 | Independent vector check | 3.11+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/sha256
cd ~/crypto-labs/c/sha256
printf 'abc' > sample.bin
pkg-config --modversion openssl
```

The file `sample.bin` is a local test file containing exactly three bytes with no trailing newline. Verify with `wc -c sample.bin`.

## Initial State

A directory containing `sample.bin`. The expected digest of the bytes `abc` is the FIPS 180-4 vector `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`. This value was verified with Python `hashlib` during preparation of this note and should still be cross-checked with the standard and with your own run.

## Step-by-Step Procedure

1. Write a one-shot hash function using `EVP_Digest`.
2. Print the digest in lowercase hexadecimal.
3. Verify it against the FIPS vector for `abc`.
4. Write a streaming hash function that reads `sample.bin` in 4096-byte chunks.
5. Confirm the streaming digest equals the one-shot digest.
6. Confirm the CLI and Python produce the same value.
7. Explain where hashes are used in signatures, integrity checks, and KDFs.

## Commands and Code

Save as `sha256_demo.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <openssl/evp.h>
#include <openssl/err.h>

#define CHUNK 4096

static void print_digest_hex(const uint8_t *digest, size_t len)
{
    for (size_t i = 0; i < len; i++) {
        printf("%02x", digest[i]);
    }
    putchar('\n');
}

static int sha256_oneshot(const uint8_t *data, size_t len,
                          uint8_t *out, unsigned int *out_len)
{
    if (EVP_Digest(data, len, out, out_len, EVP_sha256(), NULL) != 1) {
        ERR_print_errors_fp(stderr);
        return 0;
    }
    return 1;
}

static int sha256_file(const char *path, uint8_t *out, unsigned int *out_len)
{
    FILE *fp = fopen(path, "rb");
    EVP_MD_CTX *ctx = NULL;
    uint8_t buf[CHUNK];
    size_t n = 0;
    int ok = 0;

    if (fp == NULL) {
        perror("fopen");
        return 0;
    }
    ctx = EVP_MD_CTX_new();
    if (ctx == NULL) {
        fclose(fp);
        return 0;
    }
    if (EVP_DigestInit_ex(ctx, EVP_sha256(), NULL) != 1) {
        goto done;
    }
    while ((n = fread(buf, 1, sizeof(buf), fp)) > 0) {
        if (EVP_DigestUpdate(ctx, buf, n) != 1) {
            goto done;
        }
    }
    if (ferror(fp)) {
        goto done;
    }
    if (EVP_DigestFinal_ex(ctx, out, out_len) != 1) {
        goto done;
    }
    ok = 1;

done:
    if (!ok) {
        ERR_print_errors_fp(stderr);
    }
    EVP_MD_CTX_free(ctx);
    fclose(fp);
    return ok;
}

int main(void)
{
    const uint8_t abc[] = "abc";
    uint8_t digest[EVP_MAX_MD_SIZE];
    unsigned int digest_len = 0;

    if (!sha256_oneshot(abc, 3, digest, &digest_len)) return 1;
    printf("SHA-256(\"abc\") = ");
    print_digest_hex(digest, digest_len);
    printf("digest length: %u bytes\n", digest_len);

    if (!sha256_file("sample.bin", digest, &digest_len)) return 1;
    printf("SHA-256(file)   = ");
    print_digest_hex(digest, digest_len);

    return 0;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 sha256_demo.c -o sha256_demo \
    $(pkg-config --cflags --libs openssl)
./sha256_demo
openssl dgst -sha256 sample.bin
python3 -c "import hashlib; print(hashlib.sha256(open('sample.bin','rb').read()).hexdigest())"
```

`EVP_MAX_MD_SIZE` is a compile-time constant large enough for any digest OpenSSL supports, currently 64 bytes. Using it avoids buffer overflows if you later switch to SHA-512. The output length is written by the final call, so always use `digest_len` rather than assuming 32 when printing.

## Expected Output

The first digest is the verified FIPS vector. The file digest is identical because `sample.bin` contains the same three bytes:

```text
SHA-256("abc") = ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
digest length: 32 bytes
SHA-256(file)   = ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

The CLI prints `SHA2-256(sample.bin)= ba7816bf...` with slight formatting differences across versions. Python prints the same hexadecimal string. All three must match; if they do not, check for a trailing newline in the file.

## Technical Explanation

SHA-256 is a Merkle-Damgard construction with a 512-bit block size and a 256-bit output. The input is padded so its length is congruent to 448 modulo 512 bits, then the original length is appended as a 64-bit big-endian integer. The message is processed in 512-bit blocks through a compression function with 64 rounds.

The initial hash values are eight 32-bit constants derived from the square roots of the first eight primes. Each round uses rotations, shifts, and Boolean functions together with a round constant derived from cube roots of primes. The design gives strong diffusion: changing one input bit changes about half of the output bits on average.

The one-shot `EVP_Digest` call is convenient for data already in memory. The streaming API is required when the input is large or arrives incrementally, because it keeps only a fixed-size internal state. Both produce identical results; the streaming version simply feeds the same padded message through the same compression function in pieces.

An unkeyed hash provides integrity only if the expected digest is delivered through a trusted channel. If an attacker can modify both the file and its hash, the check is meaningless. For authenticity you need a keyed MAC such as HMAC-SHA256 or a digital signature.

## Mathematical Explanation

A hash function $H$ maps arbitrary-length messages to fixed-length outputs:

\[ H : \{0,1\}^* \rightarrow \{0,1\}^{256} \]

For SHA-256 the security goals are approximately:

- Preimage resistance: about $2^{256}$ work to find a message for a given digest.
- Second-preimage resistance: about $2^{256}$ work for a fixed message.
- Collision resistance: about $2^{128}$ work by the birthday attack.

The compression function uses operations on 32-bit words modulo $2^{32}$, with rotations and XOR providing diffusion and the nonlinear Boolean functions providing confusion. The message schedule expands 16 words of a block into 64 words using rotations and shifts, so each round mixes a different combination of message bits.

The padding rule ensures that two different messages never produce the same padded input, and the length field prevents length-extension-style ambiguity in the Merkle-Damgard construction. Note that length extension is a real issue for naive MAC constructions of the form $H(k \parallel m)$, which is why HMAC is designed the way it is; see [[HMAC]] and [[Hash-Length-Extension-Attacks]].

## Security Analysis

SHA-256 is currently secure for all general hashing uses. No practical collision or preimage attack against the full function is known. SHA-1 and MD5 are deprecated because collisions are practical; see [[SHA-1]] and [[MD5]].

The implementation risks are more likely than an attack on the algorithm. Common mistakes include assuming the digest is always 32 bytes, using `strlen` on binary data, printing with uppercase when a protocol requires lowercase, and forgetting that a hash comparison must be constant-time when the hash acts as a secret-derived value. In this lab the digest is public, so `memcmp` would be acceptable, but prefer `CRYPTO_memcmp` in secret contexts.

Hashing alone does not prove who created a file. Use HMAC for shared-key authenticity, digital signatures for non-repudiation, and Argon2id for passwords. Each has different requirements; see [[Password-Hashing]] and [[Digital-Signatures]].

### Notes on larger inputs and repeated use

The streaming API feeds input in chunks, but the result is independent of the chunk boundaries. Reading a file in 4096-byte pieces produces the same digest as reading it in 7-byte pieces, because the hash function sees the same concatenated byte stream. This property makes it safe to hash data as it arrives from a socket or a pipe. What must be identical is the byte order and the exact bytes; a different chunk size cannot compensate for a missing byte.

Always check the result of `fread` and `ferror`. A short read caused by an error leaves stale bytes in the buffer, and hashing them produces a plausible but wrong digest. The example checks `ferror` before finalising precisely for this reason.

A digest context can be reused with `EVP_MD_CTX_reset`, which avoids allocating a new context for every message in a loop. After resetting, call `EVP_DigestInit_ex` again. This is a small optimisation that becomes meaningful in high-throughput code. If you need SHA-512 but only 32 bytes of output, do not simply truncate a SHA-256 digest or take the first half of a SHA-512 digest as a substitute for a different standard; choose the algorithm the protocol specifies and document any truncation explicitly. See [[Hash-Length-and-Security]].

## Verification

Perform three independent checks:

1. The C program prints the FIPS vector for `abc`.
2. `openssl dgst -sha256 sample.bin` prints the same value.
3. Python `hashlib.sha256(...)` prints the same value.

Also verify streaming correctness by creating a larger file and comparing the streaming result with the one-shot result in Python:

```bash
head -c 100000 /dev/urandom > large.bin
./sha256_demo
```

You will need to adapt the program to accept a filename argument for this second test. Doing so is a useful exercise in moving from a fixed path to a command-line parameter.

## Common Errors

- Creating `sample.bin` with `echo 'abc'`, which appends a newline and produces a completely different digest.
- Using `sizeof(abc)` where the array includes the NUL byte. The example passes 3 explicitly.
- Declaring the output buffer as `uint8_t digest[32]` and later switching to SHA-512, which overflows.
- Ignoring the return value of `fread` and hashing stale buffer contents on a short read.
- Forgetting `EVP_MD_CTX_free`, which leaks a small amount of memory per call.

## Troubleshooting

If the digest differs from the expected value, check the file bytes first with `xxd sample.bin` or `od -An -tx1 sample.bin`. A trailing newline is the most common cause.

If the program fails with an error from the EVP layer, check that OpenSSL 3.x is installed and that the default provider is available. Unusual build configurations can disable legacy algorithms, although SHA-256 remains available in the default provider.

## Cleanup

```bash
rm -f sha256_demo sample.bin
```

No secrets were created; the file contained the public string `abc`.

## Knowledge Check

1. What are the block size and output size of SHA-256?
2. Why does the streaming API need only fixed memory?
3. What are the approximate work factors for preimage and collision attacks on SHA-256?
4. Why does an unkeyed hash not authenticate the creator of a message?
5. What construction should be used instead of $H(k \parallel m)$ for a MAC?

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [EVP_DigestInit manual page](https://docs.openssl.org/3.0/man3/EVP_DigestInit/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_MD SHA-2 overview](https://docs.openssl.org/3.0/man7/EVP_MD-SHA2/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF, 1997. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 9: Hash Functions and Applications](https://cacr.uwaterloo.ca/hac/about/chap9.pdf) — Menezes, Oorschot, Vanstone, 1996. Accessed 2026-11-24.
