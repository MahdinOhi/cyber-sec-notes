---
title: "Lab: OpenSSL Symmetric Encryption"
aliases:
  - openssl enc Lab
tags:
  - cryptography
  - openssl
  - lab
  - symmetric
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Symmetric Encryption

> [!info]+ Key idea
>
> `openssl enc` encrypts files with password-derived or explicit keys using traditional block and stream modes. It deliberately does not support AEAD modes such as GCM. This lab shows correct CBC and CTR usage with PBKDF2 and a random salt, explains every option, and points to authenticated alternatives.

> [!warning]+ openssl enc provides no authentication
>
> A successful decryption does not prove the data was not modified. PKCS#7 padding gives only a weak check. For real data use an AEAD cipher through EVP, as in [[C-OpenSSL-AES-GCM]], or `openssl cms` as the CLI man page recommends.

## Lab Title

File Encryption with openssl enc: CBC, CTR, PBKDF2, Salts, and the AEAD Limitation

## Objective

You will encrypt and decrypt a local text file with AES-256-CBC and AES-256-CTR, derive keys from a dummy password with PBKDF2, inspect the derived key and IV with `-p`, and explain why GCM is unavailable in this command. You will also test that modifying ciphertext is not reliably detected.

## Difficulty

Intermediate. You need file redirection and an understanding of IVs and modes; see [[CBC]] and [[CTR]].

## Learning Outcomes

After completing this lab you will be able to:

- Use `openssl enc` with `-e`, `-d`, `-in`, `-out`, and a cipher name.
- Explain what `-pbkdf2`, `-iter`, `-md`, `-salt`, and `-p` do.
- Distinguish password-based encryption from explicit `-K` and `-iv` usage.
- Explain why `-nosalt` is dangerous.
- Explain why `openssl enc` refuses GCM and what to use instead.
- Demonstrate that CBC without a MAC is malleable; see [[Padding-Oracle-Vulnerabilities]].

## Prerequisites

- [[Block-Ciphers]], [[CBC]], [[CTR]], and [[Padding-Schemes]] from Module 2.
- [[OpenSSL-Random-Bytes]] from this category.
- [[PBKDF2]] from Module 4.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Encrypt and decrypt | 3.x |
| Shell | Run commands | any |
| `xxd` or `od` | Inspect bytes | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/symmetric
cd ~/crypto-labs/openssl/symmetric
openssl version
printf 'This is a local lab file. No real data.\n' > plain.txt
openssl enc -list | grep -i aes
```

`openssl enc -list` lists the ciphers this build supports. The `grep -i aes` filter shows AES variants. Note that no GCM or CCM mode appears in that list.

## Initial State

A directory containing `plain.txt`, a local file with invented content. The password used below is a dummy lab password, not a real secret. It is written on the command line for teaching; in real use that would expose it in the process list and shell history.

## Step-by-Step Procedure

1. List supported ciphers and confirm no AEAD mode is present.
2. Encrypt `plain.txt` with AES-256-CBC and PBKDF2.
3. Inspect the derived key, IV, and salt with `-p`.
4. Decrypt to a new file and compare with the original.
5. Repeat with AES-256-CTR.
6. Change one byte of the ciphertext and observe what decryption does.
7. Try `openssl enc -aes-256-gcm` and read the error.
8. Explain what a secure alternative would look like.

## Commands and Code

Encrypt with a password and PBKDF2:

```bash
openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -md sha256 \
  -in plain.txt -out plain.enc -pass pass:LabOnlyPassword123 -p
```

Option by option: `-aes-256-cbc` selects AES with a 256-bit key in CBC mode. `-pbkdf2` selects PBKDF2 key derivation instead of the older OpenSSL-specific KDF. `-iter 100000` sets the PBKDF2 iteration count; higher values slow password guessing. `-md sha256` selects the hash inside PBKDF2; SHA-256 is the default in modern versions but stating it makes the command portable and explicit. `-in` and `-out` name the input and output files. `-pass pass:...` supplies the password directly, which is convenient in a lab but insecure in production. `-p` prints the salt, key, and IV actually used.

Decrypt and compare:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 100000 -md sha256 \
  -in plain.enc -out decrypted.txt -pass pass:LabOnlyPassword123
cmp plain.txt decrypted.txt && echo "round trip OK"
```

The `-d` flag switches to decryption. All other derivation parameters must match the encryption command exactly, except that the salt is read from the ciphertext header rather than supplied again. The `cmp` command compares files byte for byte.

Encrypt with CTR mode:

```bash
openssl enc -aes-256-ctr -pbkdf2 -iter 100000 -md sha256 \
  -in plain.txt -out plain.ctr.enc -pass pass:LabOnlyPassword123 -p

openssl enc -d -aes-256-ctr -pbkdf2 -iter 100000 -md sha256 \
  -in plain.ctr.enc -out ctr_decrypted.txt -pass pass:LabOnlyPassword123
```

CTR turns the block cipher into a stream cipher. It needs no padding, so ciphertext length equals plaintext length. It still needs a unique IV for every message under the same key.

Use explicit key and IV values instead of a password:

```bash
KEY=$(openssl rand -hex 32)
IV=$(openssl rand -hex 16)
openssl enc -aes-256-cbc -K "$KEY" -iv "$IV" -in plain.txt -out explicit.enc
openssl enc -d -aes-256-cbc -K "$KEY" -iv "$IV" -in explicit.enc -out explicit.dec
```

`-K` takes the key as hexadecimal and `-iv` takes the IV as hexadecimal. When both are supplied, no password derivation occurs and no salt is stored. You must store and transmit the IV yourself, and you must guarantee IV uniqueness. This form is mainly useful for interoperability tests; see [[C-AES-Structural-Demo]].

Base64 encode the ciphertext for text channels:

```bash
openssl enc -aes-256-cbc -pbkdf2 -iter 100000 -a \
  -in plain.txt -out plain.enc.b64 -pass pass:LabOnlyPassword123
```

The `-a` flag applies Base64 after encryption. On decryption, use `-a` as well. It does not change security; it only makes the output safe to paste into text.

Try an AEAD cipher:

```bash
openssl enc -aes-256-gcm -in plain.txt -out nope.bin -pass pass:LabOnlyPassword123
```

In OpenSSL 3.x this fails with a message stating that authenticated encryption modes are not supported by the `enc` utility. The man page explains why: the command streams output before a tag can be validated, and a pipeline consumer cannot roll back on authentication failure.

## Expected Output

Illustrative output:

```text
salt=0A1B2C3D4E5F6071
key =9F8E7D6C5B4A39281706F5E4D3C2B1A09...
iv =1D2E3F405162738495A6B7C8D9E0F123
round trip OK
```

The salt, key, and IV differ on every run. The final AEAD command should fail with an error about authenticated encryption not being supported; the exact wording varies by version.

## Technical Explanation

`openssl enc` derives a key and IV from a password, a random salt, a hash function, and an iteration count. The salt is prepended to the ciphertext when it is randomly generated, so decryption can recover it. PBKDF2 applies the hash repeatedly, making each password guess expensive. Without `-pbkdf2`, the legacy KDF is much faster and easier to attack.

CBC requires an IV that is unpredictable at encryption time. CTR requires an IV that is unique for the lifetime of the key. Reusing an IV in CTR causes keystream reuse, which leaks the XOR of plaintexts; in CBC a predictable IV enables chosen-plaintext attacks. The random IV generated by `enc` from the password derivation is acceptable for one-off files when the password itself is strong, but deterministic unique IVs are preferable in protocols.

Padding is applied to CBC but not to CTR. PKCS#7 padding appends between 1 and 16 bytes so that the plaintext length is a multiple of the block size. The decryption routine checks padding, but the check is only a weak integrity signal: random data passes with probability about 1 in 256, and an attacker can use padding behaviour as an oracle.

The version differences matter. In OpenSSL 3.0 the `-S` option no longer prepends an explicit salt to the ciphertext, so ciphertext produced with `-S` under 1.1.1 must be decrypted without `-S` under 3.x. The default digest for key derivation changed from MD5 to SHA-256 in 1.1.0. Stating `-md sha256` and `-pbkdf2` explicitly makes commands portable across versions.

## Mathematical Explanation

PBKDF2 with password $P$, salt $S$, iteration count $c$, and output length $dkLen$ computes blocks

\[ DK = T_1 \| T_2 \| \cdots, \qquad T_i = F(P, S, c, i) \]

where $F$ applies HMAC repeatedly: $U_1 = \text{HMAC}(P, S \| i)$ and $U_j = \text{HMAC}(P, U_{j-1})$, with $T_i = U_1 \oplus U_2 \oplus \cdots \oplus U_c$. Each password guess therefore costs $c$ HMAC operations. With $c = 100000$, one guess is cheap but a large dictionary attack is expensive.

CBC encryption is $C_i = E_K(P_i \oplus C_{i-1})$ with $C_0 = IV$. CTR encryption is $C_i = P_i \oplus E_K(\text{counter}_i)$. The CTR keystream is reused if the same counter block sequence appears twice, which is the same failure as reusing a one-time pad.

## Security Analysis

`openssl enc` is a file utility, not a secure storage format. It has no authentication, no version metadata, and no protection against an attacker who edits the salt or ciphertext. It is acceptable for moving non-sensitive files in a controlled lab and for learning, but not for data that matters.

The password on the command line is visible to other processes and stored in shell history. Use `-pass file:passfile` or interactive prompting instead. Even then, a human-chosen password is likely weaker than a randomly generated key.

For authenticated file encryption in a CLI workflow, the man page recommends `openssl cms`, which uses the Cryptographic Message Syntax and handles key and nonce management as part of a standard format. For new protocol work, use an AEAD cipher through EVP as in [[C-OpenSSL-AES-GCM]]. See [[Authenticated-Encryption]] and [[AEAD]].

## Verification

Verify the following:

1. `cmp plain.txt decrypted.txt` succeeds for both CBC and CTR.
2. The ciphertext file is longer than the plaintext in CBC mode because of salt, IV metadata, and padding.
3. CTR ciphertext length equals plaintext length when no password-based salt header is used; check with explicit `-K` and `-iv`.
4. Flipping a ciphertext byte in CTR changes exactly the corresponding plaintext byte.
5. `openssl enc -aes-256-gcm` fails with an AEAD-related error.

The last two checks demonstrate why unauthenticated encryption is insufficient.

## Common Errors

- Forgetting `-d` on decryption, which encrypts again and produces binary noise.
- Changing `-iter` or `-md` between encryption and decryption, causing a wrong key.
- Omitting `-pbkdf2` on one side, which uses a completely different KDF.
- Using `-nosalt`, which makes encryption deterministic for a given password and enables precomputed attacks.
- Assuming Base64 output is encrypted. It is only an encoding.

## Troubleshooting

If decryption fails with a padding error, first confirm that the password and all derivation parameters are correct. A wrong password usually produces a padding error rather than a clear diagnostic.

If a command from an older tutorial fails, check whether it uses `-S` with an explicit salt. The 3.x behaviour changed; omit `-S` when decrypting old ciphertext that has a prepended salt.

## Cleanup

```bash
rm -f plain.enc decrypted.txt plain.ctr.enc ctr_decrypted.txt \
      explicit.enc explicit.dec plain.enc.b64 nope.bin plain.txt
```

No real keys were used, but the derived keys printed by `-p` were shown in the terminal. Clear scrollback if you treat them as sensitive.

## Knowledge Check

1. Why does `openssl enc` not support GCM?
2. What do `-pbkdf2` and `-iter` accomplish?
3. What is the difference between CBC and CTR IV requirements?
4. Why is a padding check not a reliable integrity check?
5. What should you use instead of `openssl enc` for authenticated file encryption?

## References

- [openssl-enc command manual page](https://docs.openssl.org/3.0/man1/openssl-enc/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [NIST SP 800-38A: Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — NIST, 2001. Accessed 2026-11-24.
- [RFC 8018: PKCS #5 v2.1 Password-Based Cryptography](https://www.rfc-editor.org/rfc/rfc8018) — IETF, 2017. Accessed 2026-11-24.
- [openssl-cms command manual page](https://docs.openssl.org/3.0/man1/openssl-cms/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — NIST, 2007. Accessed 2026-11-24.
