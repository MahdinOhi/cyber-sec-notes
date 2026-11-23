---
title: "Lab: OpenSSL Hashing"
aliases:
  - openssl dgst Lab
tags:
  - cryptography
  - openssl
  - lab
  - hashing
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL Hashing

> [!info]+ Key idea
>
> `openssl dgst` computes unkeyed message digests from the command line. It supports SHA-2, SHA-3, SHAKE, and legacy algorithms, and it can output raw binary or hexadecimal. This lab verifies the FIPS vector for `abc`, hashes local files, compares algorithms, and explains what a digest does and does not prove.

> [!warning]+ A digest is not a MAC or a signature
>
> Anyone can recompute an unkeyed hash. It proves that two files match a digest, not who produced them. For authenticity use [[OpenSSL-HMAC]] or [[OpenSSL-Digital-Signatures]].

## Lab Title

Computing and Verifying Digests with openssl dgst

## Objective

You will hash strings and files with SHA-256, SHA-512, and SHA3-256, verify the FIPS 180-4 vector for `abc`, compare output formats, and explain the security properties of each algorithm. You will also identify deprecated algorithms that must not be used for new systems.

## Difficulty

Beginner. You need shell piping, file redirection, and basic hexadecimal notation.

## Learning Outcomes

After completing this lab you will be able to:

- Use `openssl dgst -sha256` on files and standard input.
- Verify a published hash test vector.
- List available digest algorithms with `openssl list -digest-algorithms`.
- Explain the difference between SHA-2 and SHA-3 and between SHA-256 and SHAKE256.
- Explain why MD5 and SHA-1 are deprecated; see [[MD5]] and [[SHA-1]].
- Explain why a hash alone does not authenticate data.

## Prerequisites

- [[Introduction-to-Hash-Functions]], [[SHA-2]], and [[SHA-3]] from Module 4.
- [[OpenSSL-Installation-and-Version]] from this category.
- Shell piping with `printf` and `|`.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Compute digests | 3.x |
| Shell | Run commands | any |
| Python 3 | Independent check | 3.11+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/hashing
cd ~/crypto-labs/openssl/hashing
printf 'abc' > abc.bin
openssl version
openssl list -digest-algorithms | head -30
```

Use `printf`, not `echo`, because `echo` appends a newline that changes the digest. Confirm the file is exactly three bytes with `wc -c abc.bin`.

## Initial State

A directory containing `abc.bin` with exactly the bytes `abc` and no newline. The expected SHA-256 digest is `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`, a FIPS 180-4 vector that was independently checked with Python during preparation.

## Step-by-Step Procedure

1. List available digests and identify SHA2-256, SHA2-512, SHA3-256, and SHAKE256.
2. Hash `abc.bin` with SHA-256 and compare with the FIPS vector.
3. Hash the same bytes from standard input and confirm the value is identical.
4. Hash with SHA-512 and SHA3-256 and compare digest lengths.
5. Try SHAKE256 with an output length.
6. Compare with system tools and Python.
7. Explain which algorithms are deprecated and why.

## Commands and Code

Verify the standard vector:

```bash
openssl dgst -sha256 abc.bin
printf 'abc' | openssl dgst -sha256
openssl dgst -sha512 abc.bin
openssl dgst -sha3-256 abc.bin
```

`openssl dgst -sha256 file` prints a line such as `SHA2-256(abc.bin)= ba7816bf...`. The label format varies slightly between versions. When input comes from standard input, the label is often `Standard Input` or `(stdin)=`. Only the hexadecimal value matters.

SHA-256 produces 32 bytes, shown as 64 hexadecimal characters. SHA-512 produces 64 bytes, shown as 128 characters. SHA3-256 also produces 32 bytes but uses a completely different sponge construction; see [[Sponge-Construction]].

Use SHAKE with an explicit output length:

```bash
printf 'abc' | openssl dgst -shake256 -xoflen 32
printf 'abc' | openssl dgst -shake128 -xoflen 16
```

SHAKE128 and SHAKE256 are extendable-output functions. The `-xoflen` flag specifies how many output bytes to produce. Without it, the output length is implementation-defined by default, so always set it when you need reproducibility.

Compare with other tools:

```bash
sha256sum abc.bin
python3 -c "import hashlib; print(hashlib.sha256(open('abc.bin','rb').read()).hexdigest())"
python3 -c "import hashlib; print(hashlib.sha3_256(b'abc').hexdigest())"
```

All tools must agree for the same input and algorithm. Note that Python calls the SHA-3 algorithm `sha3_256`, not `sha256`.

Hash multiple files at once:

```bash
printf 'one' > one.txt
printf 'two' > two.txt
openssl dgst -sha256 one.txt two.txt
```

Each file gets its own digest line. This is convenient for generating a list of checksums, though a format such as `sha256sum` output is easier to verify automatically.

Inspect legacy algorithms:

```bash
openssl dgst -md5 abc.bin
openssl dgst -sha1 abc.bin
```

These commands work in the default provider but must not be used for new security applications. MD5 collisions are trivial to construct, and SHA-1 chosen-prefix collisions are practical; see [[Chosen-Prefix-Collision-Attacks]].

## Expected Output

Illustrative output:

```text
SHA2-256(abc.bin)= ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
SHA2-512(abc.bin)= ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a...
SHA3-256(abc.bin)= 3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532
```

The SHA-256 and SHA3-256 values are published vectors and were checked with Python during preparation. Confirm them locally. The SHA-512 value is truncated here for readability; run the command to see all 128 characters.

## Technical Explanation

`openssl dgst` uses the EVP digest interface. The algorithm name after `-` selects the digest implementation from a provider. Hashing can be done on a file or on standard input, and the output is hexadecimal by default.

The FIPS 180-4 vector for `abc` is a standard known-answer test. A correct implementation must reproduce it exactly. If it does not, check for a trailing newline before suspecting the hash implementation.

SHA-2 and SHA-3 are different families. SHA-2 uses the Merkle-Damgard construction with 32-bit or 64-bit word operations and 64 or 80 rounds. SHA-3 uses the Keccak sponge construction with a permutation over a 1600-bit state. Both are secure, and both are standardised by NIST; see FIPS 180-4 and FIPS 202.

SHAKE128 and SHAKE256 are XOFs, not fixed-length hashes. They are useful when you need a variable amount of pseudorandom bytes from a message, for example in key derivation or randomised algorithms. Always specify the length.

An unkeyed digest has three standard properties: preimage resistance, second-preimage resistance, and collision resistance. It does not provide secrecy or authenticity. A file and its hash can both be replaced by an attacker, so checksums distributed over the same channel as the file are weak evidence.

### Choosing a digest for a purpose

General-purpose integrity work should use SHA-256 or SHA-512. SHA3-256 is equally sound and is attractive when you want algorithm diversity, meaning that a future weakness in the SHA-2 family would not automatically affect every hash in your system. SHAKE256 is useful when a protocol needs a variable-length output from a hash-like function, but it should be used through a well-specified KDF pattern rather than as an ad hoc key generator.

Digest length matters for collision resistance. A 128-bit digest such as MD5 offers only about $2^{64}$ collision work, which is now easily achievable; a 160-bit digest such as SHA-1 offers about $2^{80}$, which is within reach of well-resourced attackers for chosen-prefix collisions. SHA-256 raises the collision work to about $2^{128}$, which is why it remains the default; see [[Hash-Length-and-Security]].

When comparing a computed digest with a stored one, how you compare matters if the digest is derived from a secret. Use a constant-time comparison in that case, as described in [[Timing-Safe-Comparison]]. For a public file checksum, an ordinary comparison is fine because there is no secret to leak.

Finally, record the algorithm name alongside any digest you store. A bare hexadecimal string does not say whether it came from SHA-256, SHA3-256, or a truncated SHA-512, and the values are incompatible. Protocols solve this with algorithm identifiers or by fixing the algorithm in the specification; your lab notes should do the same.

## Mathematical Explanation

A hash function maps arbitrary-length input to a fixed-length output:

\[ H : \{0,1\}^* \rightarrow \{0,1\}^n \]

For SHA-256, $n = 256$. The expected work for a collision attack is about $2^{n/2} = 2^{128}$ operations by the birthday argument; for a preimage it is about $2^{256}$.

The SHA-2 compression function processes 512-bit blocks and maintains eight 32-bit chaining variables. Each of the 64 rounds combines message words with nonlinear functions and rotations. The design prevents an attacker from working backwards from the final state.

SHA-3's sponge absorbs input blocks into a state and then squeezes output blocks. Its capacity determines security: SHA3-256 has a capacity of 512 bits, giving 256 bits of collision security and 256 bits of preimage security. SHAKE128 has a capacity of 256 bits, giving 128 bits of security against both.

## Security Analysis

Use SHA-256 or SHA-512 for general hashing, SHA-3 when you want algorithm diversity, and SHAKE when you need variable output. Avoid MD5, SHA-1, and RIPEMD160 for new collision-sensitive designs. MD2 and RC4-related digests may require the legacy provider in OpenSSL 3.x and should not be used at all.

Hashing a password once with SHA-256 is not password storage. Passwords have low entropy and can be guessed offline at high speed. Use Argon2id, scrypt, bcrypt, or PBKDF2 with a salt and appropriate work factor; see [[Argon2id]] and [[Password-Hashing]].

Length extension is a concern when a hash is used incorrectly as a MAC. A construction such as $H(k \parallel m)$ is vulnerable because an attacker can append data and compute a valid digest without knowing $k$; see [[Hash-Length-Extension-Attacks]]. Use HMAC instead.

## Verification

Verify the following:

- `openssl dgst -sha256 abc.bin` matches the FIPS vector exactly.
- Standard-input hashing produces the same value.
- SHA-512 output is 128 hexadecimal characters.
- SHA3-256 output is 64 hexadecimal characters.
- Python and system tools agree with OpenSSL.
- Adding a newline with `echo` changes the digest, confirming that byte-exact input matters.

## Common Errors

- Using `echo 'abc'` instead of `printf 'abc'`, adding a newline.
- Comparing labels rather than digest values across tools.
- Assuming SHA3-256 is the same as SHA-256 with a different name. They are different algorithms and produce different digests.
- Omitting `-xoflen` with SHAKE, producing unpredictable output length.
- Using MD5 or SHA-1 for a new integrity scheme because an old tutorial did.

## Troubleshooting

If digests differ between tools, inspect the input bytes first with `xxd abc.bin`. Byte-level differences, especially trailing newlines, are the most common cause.

If a digest algorithm is reported as unknown, check `openssl list -digest-algorithms` for the exact name and whether the algorithm lives in the legacy provider; see [[OpenSSL-Engine-and-Providers]].

## Cleanup

```bash
rm -f abc.bin one.txt two.txt
```

No secrets were created.

## Knowledge Check

1. What is the SHA-256 digest length in bytes and hex characters?
2. Why must you use `printf` rather than `echo` for the test vector?
3. How do SHA-2 and SHA-3 differ structurally?
4. What is a XOF and which flag controls its output length?
5. Why is a checksum not an authentication mechanism?

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [FIPS 202: SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — NIST, 2015. Accessed 2026-11-24.
- [openssl-dgst command manual page](https://docs.openssl.org/3.0/man1/openssl-dgst/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 9: Hash Functions](https://cacr.uwaterloo.ca/hac/about/chap9.pdf) — Menezes, Oorschot, Vanstone, 1996. Accessed 2026-11-24.
