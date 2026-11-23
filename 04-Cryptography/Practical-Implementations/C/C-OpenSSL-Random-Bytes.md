---
title: "Lab: C OpenSSL Random Bytes with RAND_bytes"
aliases:
  - RAND_bytes Lab
tags:
  - cryptography
  - c
  - openssl
  - lab
  - randomness
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C OpenSSL Random Bytes with RAND_bytes

> [!info]+ Key idea
>
> `RAND_bytes` draws cryptographically secure random bytes from OpenSSL's random bit generator. It is the correct source for keys, nonces, IVs, and salts. This lab shows the one-shot call, the private-data variant, error handling, hexadecimal output, and secure cleanup.

> [!warning]+ Use a CSPRNG, never rand()
>
> The C library `rand()` function is predictable and must never generate keys, nonces, or tokens. See [[Secure-Random-Number-Generation]] and the CLI companion [[OpenSSL-Random-Bytes]].

## Lab Title

Generating Keys, IVs, and Nonces with RAND_bytes and RAND_priv_bytes

## Objective

You will write a small C utility that generates a requested number of random bytes, prints them as hexadecimal, and handles failure correctly. You will generate a 32-byte AES key, a 12-byte GCM nonce, and a 16-byte salt, then explain why these sizes are appropriate and how to cleanse buffers afterwards.

## Difficulty

Beginner to intermediate. You need C functions, pointers, and the compiler flags shown below.

## Learning Outcomes

After completing this lab you will be able to:

- Call `RAND_bytes` and `RAND_priv_bytes` correctly and check their return values.
- Explain the difference between public and private randomness in OpenSSL.
- Generate correctly sized key, nonce, and salt material for later labs.
- Print binary data safely as hexadecimal.
- Cleanse secret buffers with `OPENSSL_cleanse` before releasing them.
- Link a C program against `libcrypto` with `pkg-config`.

## Prerequisites

- [[Randomness-and-Entropy]] and [[Secure-Random-Number-Generation]] from Module 1.
- Basic C pointers and arrays.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL development package | `rand.h`, `crypto.h`, `libcrypto` | 3.x |
| `pkg-config` | Locate headers and libraries | 0.29+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/randbytes
cd ~/crypto-labs/c/randbytes
pkg-config --modversion openssl
```

No files are written by the program. All randomness stays in memory and is cleansed before return. If you redirect output to a file, remember that hexadecimal output is still secret material if it represents a key.

## Initial State

Empty directory. You will create `rand_bytes.c`. The program generates three buffers of different sizes and prints them. Every printed value is random and will differ on each run.

## Step-by-Step Procedure

1. Create a helper that fills a buffer with `RAND_bytes` and aborts on failure.
2. Create a helper that fills a buffer with `RAND_priv_bytes` for private keying material.
3. Add a hexadecimal printer.
4. Generate 32 bytes for an AES-256 key, 12 bytes for a GCM nonce, and 16 bytes for a salt.
5. Compile with strict warnings and link against `libcrypto`.
6. Run twice and confirm that every value changes.
7. Add `OPENSSL_cleanse` calls before the function returns.

## Commands and Code

Save as `rand_bytes.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <openssl/rand.h>
#include <openssl/crypto.h>
#include <openssl/err.h>

static int get_public_random(uint8_t *buf, size_t len)
{
    if (RAND_bytes(buf, (int)len) != 1) {
        ERR_print_errors_fp(stderr);
        return 0;
    }
    return 1;
}

static int get_private_random(uint8_t *buf, size_t len)
{
    if (RAND_priv_bytes(buf, (int)len) != 1) {
        ERR_print_errors_fp(stderr);
        return 0;
    }
    return 1;
}

static void print_hex(const char *label, const uint8_t *buf, size_t len)
{
    printf("%s (%zu bytes): ", label, len);
    for (size_t i = 0; i < len; i++) {
        printf("%02X", buf[i]);
    }
    putchar('\n');
}

int main(void)
{
    uint8_t aes_key[32];
    uint8_t gcm_nonce[12];
    uint8_t salt[16];
    int status = 1;

    if (!get_private_random(aes_key, sizeof(aes_key)))  { goto cleanup; }
    if (!get_public_random(gcm_nonce, sizeof(gcm_nonce))) { goto cleanup; }
    if (!get_public_random(salt, sizeof(salt)))          { goto cleanup; }

    print_hex("AES-256 key", aes_key, sizeof(aes_key));
    print_hex("GCM nonce  ", gcm_nonce, sizeof(gcm_nonce));
    print_hex("salt       ", salt, sizeof(salt));
    status = 0;

cleanup:
    OPENSSL_cleanse(aes_key, sizeof(aes_key));
    OPENSSL_cleanse(gcm_nonce, sizeof(gcm_nonce));
    OPENSSL_cleanse(salt, sizeof(salt));
    return status;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 rand_bytes.c -o rand_bytes \
    $(pkg-config --cflags --libs openssl)
./rand_bytes
./rand_bytes
```

An equivalent explicit link command is:

```bash
gcc -std=c11 -Wall -Wextra rand_bytes.c -o rand_bytes -lcrypto
```

`pkg-config --cflags --libs openssl` expands to the include path and library flags appropriate for your system; it is more portable than hard-coding `-I/usr/include` and `-lcrypto`. The `RAND_bytes` function takes an `int` length, so this lab casts `size_t` to `int`; keep buffers below `INT_MAX` and validate the cast in production code.

## Expected Output

The following is illustrative. Real output is random and changes on every run:

```text
AES-256 key (32 bytes): 3F9A1C... (truncated here for readability)
GCM nonce   (12 bytes): 7B02EE...
salt        (16 bytes): A14C90...
```

The full program prints all bytes with no truncation. Two consecutive runs must produce completely different values; if they do not, something is wrong with the generator or the program is not using `RAND_bytes`.

## Technical Explanation

OpenSSL 3.x builds its random bit generator on the EVP_RAND interface, with a DRBG (deterministic random bit generator) seeded from the operating system entropy source. `RAND_bytes` draws from the primary public generator, while `RAND_priv_bytes` draws from a separate private generator intended for long-lived secret values such as private keys. Using separate generators limits the impact of state exposure in one stream.

The call returns 1 on success and 0 on failure. Failure is rare but meaningful: it usually means the generator could not obtain enough entropy. Ignoring the return value is a classic bug that can silently produce predictable keys. The error queue is printed with `ERR_print_errors_fp` so you can see the underlying reason.

The three buffer sizes in this lab are deliberate. An AES-256 key needs 32 bytes. A GCM nonce is conventionally 12 bytes because that length gives the most efficient GHASH behaviour; see [[C-OpenSSL-AES-GCM]]. A 16-byte salt is a common choice for KDFs and provides ample uniqueness when generated randomly. All three are public-safe values except the key; the nonce and salt may be stored alongside the ciphertext, but the key must be protected.

`OPENSSL_cleanse` overwrites the buffer in a way that the compiler is less likely to optimise away. It does not guarantee physical erasure from flash or from swapped memory, but it is the standard portable cleanup primitive. More detail is in [[C-Memory-and-Cleanup]].

## Mathematical Explanation

A cryptographically secure pseudorandom bit generator expands a short random seed into a long sequence that is computationally indistinguishable from uniform random bits. If the seed has $n$ bits of entropy, no attacker with bounded resources should predict future outputs with advantage significantly better than $2^{-n}$.

For a randomly chosen $k$-bit value, the probability that two independent draws are equal is $2^{-k}$. With a 96-bit GCM nonce, the probability of collision after $q$ messages is approximately $q^2 / 2^{97}$ by the birthday bound. At $q = 2^{32}$ messages this is about $2^{-33}$, which is why 96 bits is considered adequate when nonces are chosen uniformly at random, and why deterministic counter-based nonce construction is preferred when many messages share a key.

A 256-bit key gives $2^{256}$ possible values, placing exhaustive search far beyond physical feasibility. The security of the generator itself is at least as important as the key length: a 256-bit key produced by `rand()` has effectively a few dozen bits of security at best.

## Security Analysis

The main threats around random generation are poor entropy sources, state reuse after fork, and failure to check return values. OpenSSL's DRBG reseeds itself and supports fork detection, but applications that fork should still be aware of the platform behaviour. In containers and virtual machines, entropy is usually supplied by the host through the kernel interface.

Do not write the generated key to a log or terminal in a real application. The hexadecimal printer exists for learning. In production, keep secret bytes in memory, use a protected store or a hardware module, and cleanse on all exit paths. The single `cleanup` label in the example ensures this happens on both success and failure.

Nonce reuse is catastrophic in GCM and in ChaCha20-Poly1305. Generate nonces randomly with `RAND_bytes` only when you can accept the birthday probability, or use a counter that is guaranteed unique for the lifetime of the key. See [[Nonce-Reuse-Symmetric]] and [[OpenSSL-Symmetric-Encryption]].

### Choosing the right random source for each object

It helps to separate values by how they will be used. A long-lived symmetric key should come from `RAND_priv_bytes` because it is a private secret that will exist for a long time. A nonce or salt is not secret, so `RAND_bytes` is sufficient; what matters for a nonce is uniqueness, not confidentiality. A password salt should be random and at least 16 bytes so that two users never share a derived key.

There is a subtle difference between random and unique. Random selection gives uniqueness only with high probability, which is fine when the number of messages is modest. A deterministic counter gives absolute uniqueness but leaks the message count and requires persistent state that survives restarts. TLS 1.3 uses a random nonce mixed into the key schedule rather than a bare counter; see [[Nonce-Reuse-Symmetric]].

If you need many keys, do not derive them by slicing one long random buffer into pieces without a KDF. Use HKDF with explicit labels so that each derived key is bound to its purpose; see [[HKDF]]. This prevents a key minted for one protocol from being valid in another.

## Verification

To verify the program:

- Run it twice and confirm all three values differ.
- Check that each line has the expected number of hex characters: 64 for the key, 24 for the nonce, 32 for the salt.
- Delete a check temporarily and confirm that the compiler still builds; then re-add it. The point is that failure handling is easy to omit by accident.
- Run under Valgrind or AddressSanitizer to confirm no memory errors; see [[C-Memory-and-Cleanup]].

## Common Errors

- Casting a negative or oversized length to `int` before calling `RAND_bytes`. Validate the range.
- Ignoring the return value and using an uninitialised buffer on failure.
- Printing secrets to a log file. Remove the hex printer in real code.
- Using `RAND_bytes` for a nonce in a protocol that requires deterministic uniqueness; random selection is not the same as guaranteed uniqueness.
- Forgetting to link `libcrypto`, which produces `undefined reference to RAND_bytes`.

## Troubleshooting

If `RAND_bytes` returns 0, print the error queue and read the reason string. On a normal desktop Linux system this should not happen. In a restricted container, check that the kernel entropy source is available.

If the linker cannot find OpenSSL, verify that the development package is installed and that `pkg-config --cflags --libs openssl` produces output. On macOS with Homebrew you may need to set `PKG_CONFIG_PATH`.

## Cleanup

```bash
rm -f rand_bytes
```

No key files were written. The hex output in your terminal is a copy of secret bytes; clear the terminal scrollback if you treat it as sensitive.

## Knowledge Check

1. What is the difference between `RAND_bytes` and `RAND_priv_bytes`?
2. Why must you check the return value of `RAND_bytes`?
3. What nonce length is conventional for GCM and why?
4. Why is `rand()` unsuitable for cryptographic key generation?
5. What does `OPENSSL_cleanse` accomplish, and what does it not guarantee?

## References

- [RAND_bytes manual page](https://docs.openssl.org/3.0/man3/RAND_bytes/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_RAND overview](https://docs.openssl.org/3.0/man7/EVP_RAND/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [NIST SP 800-90A Rev. 1: Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — NIST, 2015. Accessed 2026-11-24.
- [NIST SP 800-90B: Entropy Source Validation](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf) — NIST, 2018. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
- [OPENSSL_cleanse manual page](https://docs.openssl.org/3.0/man3/OPENSSL_cleanse/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
