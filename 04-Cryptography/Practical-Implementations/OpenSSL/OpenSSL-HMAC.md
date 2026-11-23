---
title: "Lab: OpenSSL HMAC"
aliases:
  - openssl mac Lab
  - HMAC CLI lab
tags:
  - cryptography
  - openssl
  - lab
  - mac
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: OpenSSL HMAC

> [!info]+ Key idea
>
> HMAC adds a secret key to a hash function so that a tag can be verified only by parties who know the key. OpenSSL 3.x offers two CLI routes: `openssl mac -macopt` and `openssl dgst -mac HMAC -macopt`. This lab uses both, verifies an RFC 4231 vector, and explains how to pass keys without exposing them in process listings.

> [!warning]+ Command-line keys are visible
>
> `-macopt key:...` and `-macopt hexkey:...` put the key in the command arguments, which other users may see with `ps`. Use these forms only for public test keys. For real keys use a file-based mechanism and restrict permissions.

## Lab Title

Generating and Verifying HMAC Tags with openssl mac and openssl dgst

## Objective

You will compute HMAC-SHA256 with both CLI forms, reproduce an RFC 4231 known-answer vector, verify tags over local files, and explain the exact meaning of each `-macopt` parameter. You will then describe how HMAC differs from a plain digest and from a digital signature.

## Difficulty

Intermediate. You need the digest lab from [[OpenSSL-Hashing]] and familiarity with hexadecimal input.

## Learning Outcomes

After completing this lab you will be able to:

- Use `openssl mac -digest SHA256 -macopt hexkey:... HMAC`.
- Use `openssl dgst -sha256 -mac HMAC -macopt key:...`.
- Verify the RFC 4231 vector for HMAC-SHA256.
- Explain the role of the key, digest, and tag.
- Explain why a MAC cannot provide non-repudiation; see [[MAC-vs-Digital-Signature]].
- Avoid leaking keys through shell history and process arguments.

## Prerequisites

- [[HMAC]] and [[Message-Authentication-Codes]] from Module 4.
- [[OpenSSL-Hashing]] from this category.
- [[C-OpenSSL-HMAC]] for the C equivalent.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| OpenSSL CLI | Compute HMAC | 3.x |
| Shell | Run commands | any |
| Python 3 | Independent vector check | 3.11+ |

## Environment Setup

```bash
mkdir -p ~/crypto-labs/openssl/hmac
cd ~/crypto-labs/openssl/hmac
openssl version
printf 'The quick brown fox jumps over the lazy dog' > message.txt
openssl list -mac-algorithms
```

`openssl list -mac-algorithms` confirms that HMAC is available. The file `message.txt` contains the RFC 4231 test message with no trailing newline; verify with `wc -c message.txt`, which should print 43.

## Initial State

A directory containing `message.txt`. The expected HMAC-SHA256 tag for key `key` and this message is `f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8`, from RFC 4231 test case 2 and verified with Python during preparation.

## Step-by-Step Procedure

1. Confirm the message file length is 43 bytes.
2. Compute the tag with `openssl dgst -mac HMAC`.
3. Compute the same tag with `openssl mac`.
4. Compare both with the RFC 4231 value and with Python.
5. Compute a tag over a different local file.
6. Change one character of the message and observe the tag change.
7. Explain how a verifier would use the tag safely.

## Commands and Code

Using `openssl dgst`:

```bash
openssl dgst -sha256 -mac HMAC -macopt key:key message.txt
```

`-sha256` selects the underlying hash. `-mac HMAC` selects the MAC construction. `-macopt key:key` supplies the literal key `key`. The output is `HMAC-SHA2-256(message.txt)= <hex tag>`.

Using the hexadecimal form of the key:

```bash
openssl dgst -sha256 -mac HMAC -macopt hexkey:6b6579 message.txt
```

`hexkey` takes hexadecimal bytes. The string `6b6579` is the ASCII encoding of `key`. This form is useful for binary keys and for RFC test vectors.

Using the dedicated `openssl mac` command:

```bash
printf 'The quick brown fox jumps over the lazy dog' | \
  openssl mac -digest SHA256 -macopt hexkey:6b6579 HMAC
```

`openssl mac` takes the algorithm name as a positional argument, here `HMAC`. `-digest SHA256` names the underlying digest. `-macopt` supplies the key. The output is the raw tag as hexadecimal with no label, which is convenient for scripting.

Compute a tag over another local file:

```bash
printf 'local integrity check' > local.txt
openssl mac -digest SHA256 -macopt hexkey:6b6579 -in local.txt HMAC
```

The `-in` flag reads a file instead of standard input. The key is still a dummy public test key.

Verify with Python:

```bash
python3 -c "import hmac,hashlib; print(hmac.new(b'key', open('message.txt','rb').read(), hashlib.sha256).hexdigest())"
```

The Python output must match the OpenSSL output exactly.

Demonstrate sensitivity:

```bash
printf 'The quick brown fox jumps over the lazy dog.' | \
  openssl mac -digest SHA256 -macopt hexkey:6b6579 HMAC
```

Adding one period changes the tag completely. That is the avalanche property inherited from the underlying hash.

## Expected Output

Illustrative output with the verified RFC 4231 vector:

```text
HMAC-SHA2-256(message.txt)= f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
```

The first line is from `openssl dgst` and includes a label; the second is from `openssl mac` and contains only the tag. Confirm both locally.

## Technical Explanation

HMAC nests the hash function twice with two keys derived from the secret: an inner pad and an outer pad. The result is a tag of the same length as the hash output, 32 bytes for SHA-256. A verifier who knows the key recomputes the tag and compares it with the received value.

The two CLI forms are equivalent for HMAC. `openssl dgst -mac HMAC` is older and uses the digest command's option syntax. `openssl mac` is the newer dedicated interface introduced with the EVP_MAC API in OpenSSL 3.0. Both call the same provider implementation. New scripts should prefer `openssl mac` for clarity, but both will remain for the foreseeable future.

`hexkey` is often safer than `key` because it accepts arbitrary bytes, including NUL, which cannot be passed as a normal command-line string. However, both expose the key in the process arguments. For real keys, consider reading the key from a protected file and using the EVP_MAC API from C, as in [[C-OpenSSL-HMAC]].

Tag comparison must be constant-time. Command-line tools do not expose this detail, but any application you write should use `CRYPTO_memcmp` or an equivalent. A naive early-exit comparison can leak the tag byte by byte; see [[Timing-Safe-Comparison]].

### Choosing the underlying digest

HMAC is defined for any cryptographic hash, but the security you get depends on the digest and tag length. HMAC-SHA256 is a good general choice. HMAC-SHA512 produces a larger tag and may be faster on 64-bit hardware, though the extra bytes are rarely needed. HMAC-SHA3-256 is available in OpenSSL 3.x and gives algorithm diversity if your protocol calls for it. Avoid HMAC-MD5 and HMAC-SHA1 in new designs: even though HMAC's structure is more robust than a plain hash, a weak underlying digest reduces the collision-based security margin; see [[MD5]] and [[SHA-1]].

When storing or transmitting a tag, store the algorithm name with it. A 32-byte value could be HMAC-SHA256 or a truncated HMAC-SHA512, and a verifier that guesses wrong will reject genuine messages. Most protocols either fix the algorithm in the specification or include an identifier in the message.

For automated verification, prefer `openssl mac` because it prints only the tag, with no label to strip. Capture the expected value into a file and compare with `cmp` in a script, but remember that `cmp` is not constant-time — that is fine for offline test vectors and wrong for an online verification service, which should use a library call such as `CRYPTO_memcmp`; see [[Timing-Safe-Comparison]].

## Mathematical Explanation

HMAC is defined as

\[ \text{HMAC}_K(m) = H\big((K' \oplus opad) \parallel H((K' \oplus ipad) \parallel m)\big) \]

where $K'$ is the key padded to the hash block length, `ipad` is `0x36` repeated, and `opad` is `0x5C` repeated. For SHA-256 the block length is 64 bytes and the tag is 32 bytes.

The nested construction prevents length-extension attacks. If an attacker appends data to $m$, they cannot compute the outer hash because they do not know $K' \oplus opad$. This is why $H(k \parallel m)$ is insecure but HMAC is not; see [[Hash-Length-Extension-Attacks]].

The probability that a random tag matches the expected 256-bit tag is $2^{-256}$. Truncating tags reduces this: a 128-bit tag gives $2^{-128}$, which is usually still safe, while a 64-bit tag gives $2^{-64}$ and needs careful analysis of the number of verification attempts.

## Security Analysis

HMAC provides integrity and authenticity relative to a shared key. It does not provide confidentiality: the message is not encrypted. It does not provide non-repudiation: any party with the key could have created the tag. If you need proof of origin to a third party, use a digital signature instead; see [[OpenSSL-Digital-Signatures]].

Key management is still required. A 32-byte random key generated with `openssl rand 32 -out hmac.key` is appropriate. The same key must not be reused across unrelated protocols without domain separation, and it must not be reused as an encryption key; see [[Key-Separation]] in `Practical-Implementations/Key-Management/`.

Do not store the key alongside the data it authenticates. If both are in the same file or directory, an attacker who can modify the message can also modify the tag.

## Verification

Verify the following:

- Both CLI forms produce the same tag.
- The tag matches RFC 4231 test case 2.
- Python produces the same tag.
- Changing the message changes the tag.
- Changing the key changes the tag.
- Using `hexkey:6b6579` is equivalent to `key:key`.

An additional RFC 4231 case uses a 20-byte key of `0x0b` and the message `Hi There`. Its HMAC-SHA256 value can be checked with:

```bash
printf 'Hi There' | openssl mac -digest SHA256 \
  -macopt hexkey:0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b HMAC
```

Compare the result with the value in RFC 4231 rather than trusting a remembered string.

## Common Errors

- Using `echo` instead of `printf`, adding a newline and changing the tag.
- Mixing `key:` and `hexkey:` semantics. `key:6b6579` uses the literal ASCII characters `6b6579`, not the bytes they encode.
- Passing a binary key as `key:` instead of `hexkey:`. Shell strings cannot carry NUL bytes.
- Assuming the tag is a signature. It is not.
- Forgetting to include the same digest on verification. HMAC-SHA256 and HMAC-SHA512 tags are incompatible.

## Troubleshooting

If the computed tag differs from the RFC vector, inspect the input bytes first with `xxd message.txt`. A trailing newline is the most common cause. Then check that the key form is correct.

If `openssl mac` reports an unknown algorithm, check `openssl list -mac-algorithms` and confirm that the positional argument is `HMAC` in upper case.

## Cleanup

```bash
rm -f message.txt local.txt
```

No persistent keys were created. If you generated a key file for testing, delete it and clear terminal scrollback containing key material.

## Knowledge Check

1. What does `-macopt hexkey:` add compared with `-macopt key:`?
2. Why is HMAC not vulnerable to length extension?
3. What does a valid HMAC prove, and what does it not prove?
4. Which CLI form is newer in OpenSSL 3.x?
5. Why must an application compare tags with `CRYPTO_memcmp`?

## References

- [openssl-mac command manual page](https://docs.openssl.org/3.0/man1/openssl-mac/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [openssl-dgst command manual page](https://docs.openssl.org/3.0/man1/openssl-dgst/) — OpenSSL Project, 3.0. Accessed 2026-11-24.
- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF, 1997. Accessed 2026-11-24.
- [RFC 4231: Identifiers and Test Vectors for HMAC-SHA-224, -256, -384 and -512](https://www.rfc-editor.org/rfc/rfc4231) — IETF, 2005. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — NIST, 2008. Accessed 2026-11-24.
