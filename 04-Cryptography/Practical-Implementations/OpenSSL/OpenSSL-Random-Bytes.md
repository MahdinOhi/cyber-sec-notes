---
title: "Lab: OpenSSL Random Bytes"
aliases:
  - openssl rand Lab
tags:
  - cryptography
  - openssl
  - lab
  - randomness
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Random Bytes

> [!info]+ Key idea
>
> `openssl rand` produces cryptographically secure random bytes from the same generator used by `RAND_bytes`. It is the correct CLI source for keys, salts, nonces, and test data. This lab covers hexadecimal and base64 output, writing to files, resuming a generator stream, and the mistakes that leak secrets through shell history.

> [!warning]+ Random bytes are secret if you call them a key
>
> Printing a random value to a terminal is fine for a lab. Printing a real key exposes it to scrollback, logs, and process listings. Use file output with restrictive permissions for anything you intend to keep.

## Lab Title

Generating and Handling Random Material with openssl rand

## Objective

You will generate raw, hexadecimal, and base64 random bytes, write them to local files, control permissions, and inspect the results. You will explain the difference between public and private randomness and when to use each, linking the CLI behaviour to the C implementation in [[C-OpenSSL-Random-Bytes]].

## Difficulty

Beginner. You need shell redirection and basic file permissions.

## Learning Outcomes

After completing this lab you will be able to:

- Use `openssl rand` with `-hex`, `-base64`, `-out`, and `-writerand`.
- Explain that the number argument is a count of bytes, not bits or characters.
- Generate a 32-byte AES key, a 16-byte salt, and a 12-byte nonce.
- Set restrictive permissions on files containing key material.
- Explain why `rand` uses a CSPRNG and why `/dev/urandom` is an alternative on Linux.
- Avoid exposing secrets through shell history and process arguments.

## Prerequisites

- [[Randomness-and-Entropy]] and [[Secure-Random-Number-Generation]] from Module 1.
- [[OpenSSL-Installation-and-Version]] from this category.
- Basic shell redirection.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Generate randomness | 3.x |
| Shell | Run commands | any |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/random
cd ~/crypto-labs/openssl/random
umask 077
openssl version
```

`umask 077` makes newly created files readable only by the owner. It applies to the current shell session. This is a simple way to avoid accidentally creating world-readable key files.

## Initial State

An empty directory. No keys or certificates exist. All values generated in this lab are local and disposable.

## Step-by-Step Procedure

1. Check the OpenSSL version.
2. Generate 16 raw bytes and inspect the byte count.
3. Generate 32 bytes in hexadecimal and verify the character count is 64.
4. Generate 32 bytes in base64 and verify it decodes back to 32 bytes.
5. Write a key to a file with `-out` and check the file mode.
6. Use `-writerand` to save generator state and `-rand` to reuse it.
7. Generate the key sizes needed by later labs and record them.

## Commands and Code

Basic generation:

```bash
openssl rand 16
openssl rand -hex 16
openssl rand -base64 16
```

The final argument is the number of bytes to generate. `openssl rand 16` writes 16 raw bytes, which may include NUL bytes and control characters, so it is not terminal-friendly. The `-hex` flag prints each byte as two hexadecimal characters, producing 32 characters for 16 bytes. The `-base64` flag produces Base64 text, about 24 characters for 16 bytes including possible padding.

Write directly to a file:

```bash
openssl rand -hex 32 -out aes_key.hex
wc -c aes_key.hex
ls -l aes_key.hex
```

`-out file` redirects output to the named file. With `-hex`, the file contains 64 hexadecimal characters plus a trailing newline. Inspect the mode with `ls -l`; with `umask 077` it should be `-rw-------`.

Generate material for later labs:

```bash
openssl rand 32 -out aes256.key
openssl rand 12 -out gcm12.nonce
openssl rand 16 -out kdf.salt
openssl rand -hex 32 > lab_token.txt
```

Each file contains exactly the requested number of bytes when no encoding flag is used. Verify with `wc -c`. The redirection in the last command creates a separate text file; the `umask` still applies.

Save and restore generator state:

```bash
openssl rand 32 -out state1.bin -writerand rng_state
openssl rand 32 -out state2.bin -rand rng_state
```

`-writerand file` writes the generator state after producing the requested bytes. `-rand file` reads that state as additional input. This can be useful for reproducible testing inside a lab, but it is not a way to create production keys: anyone with the state file can reproduce the outputs. Delete `rng_state` after the test.

Decode Base64 back to bytes:

```bash
openssl rand -base64 32 -out blob.b64
openssl base64 -d -in blob.b64 -out blob.bin
wc -c blob.bin
```

`openssl base64 -d` decodes Base64. The `-in` and `-out` flags specify files instead of standard input and output. The decoded file should contain 32 bytes.

## Expected Output

Illustrative output. Random values differ on every run:

```text
3F9A1C7B... (64 hexadecimal characters)
-rw------- 1 user user 65 aes_key.hex
32 blob.bin
```

The `aes_key.hex` file is 65 bytes because 64 hex characters are followed by a newline. The decoded `blob.bin` is exactly 32 bytes. Confirm these counts locally.

## Technical Explanation

`openssl rand` calls `RAND_bytes`, which draws from OpenSSL's cryptographically secure pseudorandom number generator. In OpenSSL 3.x the generator is built on the EVP_RAND interface with a DRBG seeded from the operating system entropy source. If seeding fails, the command fails rather than producing weak output.

The number of bytes matters. A 256-bit AES key needs 32 bytes. A 128-bit key needs 16. A GCM nonce is conventionally 12 bytes. A salt for a KDF is commonly 16 bytes or more. Confusing bits and bytes is a frequent source of errors: 256 bits is 32 bytes, not 256 bytes.

Hexadecimal and Base64 are encodings, not encryption. They change how bytes are displayed but preserve the underlying values. Hex is convenient for humans and for test vectors; Base64 is compact for text channels. Both increase the size of the data: hex doubles it, Base64 expands it by roughly one third.

The `-writerand` and `-rand` options exist mainly for testing and for seeding in environments with limited entropy. They must not become part of a production key-generation workflow. Store generator state as carefully as a key, and delete it when finished.

### Choosing output forms

The three output forms serve different purposes. Raw output is what you want when a key or nonce will be consumed by another program, because it contains exactly the requested bytes. Hexadecimal output is readable and easy to paste into a test vector, but it doubles the size and must be decoded before use. Base64 is more compact than hex and survives text channels, but it still needs decoding and may contain line breaks that a strict parser rejects.

Do not treat `-base64` output as a password. It is an encoding of random bytes, not a memorable secret, and its length is predictable from the input length. A random 32-byte key printed as Base64 is about 44 characters long; an attacker knows that and can focus on the encoding rather than guessing a phrase.

The `-out` flag is safer than shell redirection for one reason: it avoids a class of mistakes where an option is printed to stdout and captured accidentally. Both forms respect the process umask, so set `umask 077` before generating key material. If you must print a key to inspect it, remember that terminal scrollback, screen sharing, and shell logs now contain a secret. Clear them when the lab ends.

For reproducibility in tests, fix the generator state with `-writerand` and reuse it with `-rand`. That produces the same bytes again, which is useful for a deterministic test harness. It is never appropriate for generating real keys: anyone who obtains the saved state can reconstruct every output derived from it.

## Mathematical Explanation

A CSPRNG expands a seed of $n$ bits into a long stream that is computationally indistinguishable from uniform randomness. For a uniformly random $k$-byte value, there are $2^{8k}$ possibilities. A 32-byte key therefore has $2^{256}$ possible values, and guessing it correctly has probability $2^{-256}$ per attempt.

When choosing nonces at random, collisions matter. For 96-bit nonces, the birthday bound gives a collision probability of approximately $q^2 / 2^{97}$ after $q$ messages. At $q = 2^{32}$ this is about $2^{-33}$, which is acceptable for many systems but not all. Deterministic counter-based nonces avoid this entirely; see [[Nonce-Reuse-Symmetric]].

Base64 encoding maps every three bytes to four characters drawn from a 64-character alphabet. The expansion factor is $4/3$, with padding to a multiple of four. Hex maps every byte to two characters, giving an expansion factor of 2.

## Security Analysis

The main risks are exposure and misuse. Values printed to a terminal remain in scrollback. Values passed as shell arguments can appear in the process list. Values written to files inherit the directory and umask permissions. The example sets `umask 077` to address the last of these.

Never use `openssl rand` output directly as a password that a human must remember. Random bytes are not memorable. Use a password manager or a dice-based method, and then derive keys from the password with a proper KDF.

Do not reuse a random value for multiple purposes. A key, a nonce, and a salt must be independent. Using one generated value in three roles can create subtle interactions; see [[Key-Separation]] in `Practical-Implementations/Key-Management/`.

## Verification

Verify the following locally:

- `openssl rand -hex 16` prints exactly 32 hexadecimal characters.
- `openssl rand 16 | wc -c` prints 16.
- `openssl base64 -d` recovers the original byte count.
- Two consecutive calls produce different values.
- Files written with `umask 077` have mode 0600.

An independent check with the kernel source on Linux is:

```bash
head -c 32 /dev/urandom | xxd -p
```

This does not produce the same bytes, of course, but confirms the expected byte count and format.

## Common Errors

- Assuming `-hex 32` produces 32 characters. It produces 64.
- Forgetting that raw binary output can corrupt a terminal or a text file.
- Writing a key file before setting `umask`, leaving it world-readable.
- Treating `-writerand` state as harmless. It can reproduce past outputs.
- Using shell redirection to a file in a directory shared with other users.

## Troubleshooting

If the output looks like garbage, you probably omitted `-hex` or `-base64`. Raw bytes are expected to be non-printable.

If a file has unexpected permissions, check the current `umask` and the directory's default ACLs. Re-create the file after setting `umask 077`, or use `chmod 600` explicitly.

## Cleanup

```bash
rm -f aes_key.hex aes256.key gcm12.nonce kdf.salt lab_token.txt \
      state1.bin state2.bin rng_state blob.b64 blob.bin
```

If these were real keys, secure deletion on SSD and copy-on-write filesystems would need additional care; see [[C-Memory-and-Cleanup]] for the limits of overwriting.

## Knowledge Check

1. What does the final numeric argument to `openssl rand` mean?
2. How many characters does `-hex 32` print?
3. Why set `umask 077` before generating key files?
4. What is the danger of keeping a `-writerand` state file?
5. Why must a nonce and a key be independently generated?

## References

- [openssl-rand command manual page](https://docs.openssl.org/3.0/man1/openssl-rand/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RAND_bytes manual page](https://docs.openssl.org/3.0/man3/RAND_bytes/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [NIST SP 800-90A Rev. 1: Random Bit Generation](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 4086: Randomness Requirements for Security](https://www.rfc-editor.org/rfc/rfc4086) — IETF, 2005. Accessed 2026-11-24.
- [Linux urandom manual page](https://man7.org/linux/man-pages/man4/random.4.html) — Linux man-pages project, current. Accessed 2026-11-24.
