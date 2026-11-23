---
title: "Lab: C OpenSSL X25519 Key Agreement"
aliases:
  - X25519 in C
tags:
  - cryptography
  - c
  - openssl
  - lab
  - key-exchange
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C OpenSSL X25519 Key Agreement

> [!info]+ Key idea
>
> X25519 is an elliptic-curve Diffie-Hellman function on Curve25519. Two parties exchange 32-byte public keys and independently compute the same 32-byte shared secret. That raw secret is not a usable key; it must pass through a KDF such as HKDF before being used for encryption.

> [!warning]+ Unauthenticated key exchange is vulnerable to interception
>
> X25519 alone does not authenticate the peer. A man in the middle can substitute public keys. Real protocols combine X25519 with signatures or certificates; see [[Authenticated-Key-Exchange]] and [[Man-in-the-Middle-DH]].

## Lab Title

Two-Party X25519 Shared Secret Derivation with EVP_PKEY

## Objective

You will generate two independent X25519 key pairs, derive the shared secret on each side with `EVP_PKEY_derive`, confirm that the two 32-byte values match, and explain why the result must be passed through a KDF before use as an AES-GCM key.

## Difficulty

Intermediate. You need the EVP_PKEY pattern from [[C-OpenSSL-Ed25519]] and the Diffie-Hellman concept from [[X25519]].

## Learning Outcomes

After completing this lab you will be able to:

- Generate X25519 key pairs with the EVP provider interface.
- Use `EVP_PKEY_set1_peerkey` to supply the other party's public key.
- Derive a shared secret with the two-call `EVP_PKEY_derive` pattern.
- Confirm that both parties obtain identical output.
- Explain why the raw shared secret is not a symmetric key.
- Explain how HKDF turns the secret into one or more session keys; see [[HKDF]].

## Prerequisites

- [[X25519]], [[Curve25519]], [[Key-Agreement]], and [[HKDF]] from Modules 3 and 4.
- [[C-OpenSSL-Ed25519]] from this category.
- OpenSSL 3.x development headers.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C | GCC 12+ / Clang 15+ |
| OpenSSL headers and libcrypto | EVP_PKEY API | 3.x |
| `pkg-config` | Link flags | 0.29+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/c/x25519
cd ~/crypto-labs/c/x25519
pkg-config --modversion openssl
```

The program writes no files. Both parties are simulated in one process, which keeps the shared secret visible for teaching. In a real protocol the public keys travel over the network and private keys never leave their owners.

## Initial State

Empty directory. You will create `x25519_demo.c`. The two parties are named Alice and Bob, following the standard convention. All keys are generated fresh on every run.

## Step-by-Step Procedure

1. Generate an X25519 key pair for Alice and another for Bob.
2. Create a derivation context for Alice and set Bob's public key as the peer.
3. Determine the secret length with a NULL output call, allocate, and derive.
4. Repeat with Bob's context and Alice's public key.
5. Compare the two secrets with `CRYPTO_memcmp`.
6. Print them in hexadecimal and confirm they are identical.
7. Explain the next step: feeding the secret into HKDF with context-specific info.

## Commands and Code

Save as `x25519_demo.c`:

```c
#include <stdio.h>
#include <stdint.h>
#include <openssl/evp.h>
#include <openssl/crypto.h>
#include <openssl/err.h>

static EVP_PKEY *generate_x25519_key(void)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_name(NULL, "X25519", NULL);
    EVP_PKEY *pkey = NULL;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_keygen_init(ctx) <= 0) goto done;
    if (EVP_PKEY_keygen(ctx, &pkey) <= 0) goto done;

done:
    if (pkey == NULL) ERR_print_errors_fp(stderr);
    EVP_PKEY_CTX_free(ctx);
    return pkey;
}

static int derive_secret(EVP_PKEY *our_key, EVP_PKEY *peer_key,
                         uint8_t **secret, size_t *secret_len)
{
    EVP_PKEY_CTX *ctx = EVP_PKEY_CTX_new_from_pkey(NULL, our_key, NULL);
    size_t len = 0;
    int ok = 0;

    if (ctx == NULL) goto done;
    if (EVP_PKEY_derive_init(ctx) <= 0) goto done;
    if (EVP_PKEY_derive_set_peer(ctx, peer_key) <= 0) goto done;
    if (EVP_PKEY_derive(ctx, NULL, &len) <= 0) goto done;
    *secret = OPENSSL_malloc(len);
    if (*secret == NULL) goto done;
    if (EVP_PKEY_derive(ctx, *secret, &len) <= 0) goto done;
    *secret_len = len;
    ok = 1;

done:
    if (!ok) ERR_print_errors_fp(stderr);
    EVP_PKEY_CTX_free(ctx);
    return ok;
}

static void print_hex(const char *label, const uint8_t *buf, size_t len)
{
    printf("%s (%zu bytes): ", label, len);
    for (size_t i = 0; i < len; i++) printf("%02X", buf[i]);
    putchar('\n');
}

int main(void)
{
    EVP_PKEY *alice = NULL, *bob = NULL;
    uint8_t *secret_a = NULL, *secret_b = NULL;
    size_t len_a = 0, len_b = 0;
    int status = 1;

    alice = generate_x25519_key();
    bob = generate_x25519_key();
    if (alice == NULL || bob == NULL) goto cleanup;

    if (!derive_secret(alice, bob, &secret_a, &len_a)) goto cleanup;
    if (!derive_secret(bob, alice, &secret_b, &len_b)) goto cleanup;

    print_hex("Alice's secret", secret_a, len_a);
    print_hex("Bob's secret  ", secret_b, len_b);

    if (len_a == len_b && CRYPTO_memcmp(secret_a, secret_b, len_a) == 0) {
        printf("shared secrets match\n");
        status = 0;
    } else {
        printf("shared secrets DIFFER\n");
    }

cleanup:
    if (secret_a != NULL) OPENSSL_cleanse(secret_a, len_a);
    if (secret_b != NULL) OPENSSL_cleanse(secret_b, len_b);
    OPENSSL_free(secret_a);
    OPENSSL_free(secret_b);
    EVP_PKEY_free(alice);
    EVP_PKEY_free(bob);
    return status;
}
```

Compile and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 x25519_demo.c -o x25519_demo \
    $(pkg-config --cflags --libs openssl)
./x25519_demo
```

`EVP_PKEY_derive_set_peer` increments the reference count of the peer key, so freeing both keys separately is correct. The two-call derivation pattern mirrors encryption: a NULL output computes the required length, then a real buffer receives the secret. X25519 always derives 32 bytes.

## Expected Output

Illustrative output. Keys and secrets are random and change on every run:

```text
Alice's secret (32 bytes): XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Bob's secret   (32 bytes): XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
shared secrets match
```

The two hexadecimal lines must be identical. Never copy a published X25519 secret as a fixed vector for a freshly generated key pair; use the RFC 7748 test vectors if you need known-answer testing, and label them as such.

## Technical Explanation

Diffie-Hellman lets two parties agree on a shared value over an insecure channel. Alice has private scalar $a$ and public value $A = aG$; Bob has $b$ and $B = bG$. Alice computes $aB = abG$, and Bob computes $bA = baG$. Both arrive at the same point, whose encoding becomes the shared secret. An observer sees $A$ and $B$ but cannot feasibly recover $abG$ without solving the elliptic-curve discrete logarithm problem.

X25519 uses the Montgomery curve $y^2 = x^3 + 486662x^2 + x$ over the field $p = 2^{255}-19$, with a base point of order $8l$ where $l$ is a large prime. It uses only the $x$ coordinate, which enables fast and constant-time Montgomery ladder arithmetic. The private scalar is clamped to fix certain bits, and the function handles all 32-byte strings as valid public keys, which avoids many invalid-curve pitfalls.

The raw 32-byte output has uniform-looking bits but is not automatically a good symmetric key. It may have biases, and it contains no protocol context such as participant identities or a session identifier. HKDF extracts and expands it into keys with explicit labels, ensuring that keys used in different contexts are independent; see [[HKDF]] and [[HKDF-in-TLS]].

## Mathematical Explanation

The shared point is

\[ S = a \cdot B = b \cdot A = (ab) \cdot G \]

where all operations are scalar multiplication on Curve25519 and the encoded $x$ coordinate of $S$ is the output. Security rests on the computational Diffie-Hellman assumption in this group, with about 128 bits of security.

HKDF is typically applied as

\[ \text{PRK} = \text{HMAC}(\text{salt}, \text{IKM}), \qquad \text{OKM} = \text{HMAC}(\text{PRK}, \text{info} \parallel 1) \]

where IKM is the raw shared secret, salt may be derived from the transcript, and info binds the derived key to a specific use. Deriving separate keys for each direction and for encryption versus authentication avoids cross-protocol confusion.

## Security Analysis

The biggest weakness of unauthenticated Diffie-Hellman is the man in the middle. An attacker can run one exchange with Alice and another with Bob, obtaining two separate shared secrets while relaying traffic. Both parties believe the exchange succeeded. Authentication via signatures, certificates, or a pre-shared key is required; see [[Authenticated-Key-Exchange]] and TLS 1.3 in [[TLS-1.3]].

X25519 has good implementation properties. It is constant-time when implemented correctly, accepts all public key encodings without leaking information through rejection behaviour, and produces a fixed-length secret. The main remaining risks are key lifetime and reuse. Long-term static keys do not provide forward secrecy; ephemeral keys per session do. See [[Forward-Secrecy-DH]].

Do not use the raw shared secret directly as an AES-GCM key. Apart from the lack of context separation, using the same derived key in multiple protocols can create cross-protocol attacks. Always derive with HKDF and distinct info strings.

### Turning the secret into session keys

The usual next step is HKDF-Extract followed by HKDF-Expand. The raw X25519 output becomes the input keying material; the salt can be a public value derived from the handshake transcript; and the info string names the protocol, the key purpose, and the participants. Expanding twice with different info strings produces one key for each direction, so a reflection attack cannot make a client decrypt its own messages as if they came from the server.

OpenSSL exposes this through `EVP_KDF_fetch(NULL, "HKDF", NULL)` with parameters such as `OSSL_KDF_PARAM_DIGEST`, `OSSL_KDF_PARAM_KEY`, `OSSL_KDF_PARAM_SALT`, and `OSSL_KDF_PARAM_INFO`. The same provider model used for ciphers applies here, so the KDF implementation can come from the default or FIPS provider. A full HKDF lab is outside this note; see [[HKDF]] and [[HKDF-in-TLS]].

Ephemeral keys are the other half of the design. If both parties use a long-term static X25519 key, an attacker who records traffic and later steals that key can decrypt everything. Generating a fresh key pair for each session provides forward secrecy, which is why TLS 1.3 uses ephemeral key shares by default; see [[Forward-Secrecy-DH]] and [[TLS-1.3]].

## Verification

Verify the following:

- Both derived secrets are 32 bytes.
- The two secrets are byte-for-byte identical.
- Regenerating keys produces different secrets.
- If you add a third key pair, its secret differs from the first pair's.
- CLI cross-check: export public keys with `openssl pkey -pubout` and derive with `openssl pkeyutl -derive`, as shown in [[OpenSSL-ECC-Key-Generation]].

For known-answer testing, use the RFC 7748 section 5.2 vectors, which give fixed scalar and public key inputs and a fixed expected shared value. Those vectors intentionally use fixed inputs; do not confuse them with the random keys in this lab.

## Common Errors

- Passing a private key where a public key is expected as the peer. The derive call will fail or produce a value inconsistent with the other side.
- Using the raw 32-byte secret as an AES key without KDF.
- Forgetting to cleanse the derived secrets on all exit paths.
- Assuming X25519 authenticates the peer. It does not.
- Confusing X25519 with Ed25519. X25519 is for key agreement, Ed25519 for signatures; the keys are not interchangeable.

## Troubleshooting

If `EVP_PKEY_derive_set_peer` fails, print the error queue and check that the peer key is an X25519 key containing a public component. A private-only key object will not work.

If the secrets differ, confirm that Alice uses Bob's public key and Bob uses Alice's. Reversing them still produces a secret, but it will not be the same on both sides in an incorrectly wired simulation.

## Cleanup

```bash
rm -f x25519_demo
```

No key files were written. The derived secrets were cleansed in memory by the program.

## Knowledge Check

1. What mathematical problem makes X25519 secure?
2. Why do Alice and Bob obtain the same secret?
3. Why must the raw shared secret go through HKDF?
4. What authentication is missing from a bare X25519 exchange?
5. What is the difference between X25519 and Ed25519?

## References

- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [EVP_PKEY-X25519 overview](https://docs.openssl.org/3.0/man7/EVP_PKEY-X25519/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [EVP_PKEY_derive manual page](https://docs.openssl.org/3.0/man3/EVP_PKEY_derive/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [RFC 8446: TLS 1.3, key schedule and key shares](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
