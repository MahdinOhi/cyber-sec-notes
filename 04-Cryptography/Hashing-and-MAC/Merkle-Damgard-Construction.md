---
title: Merkle-Damgård Construction
aliases:
  - Merkle Damgard Construction
  - Iterated Hash Construction
tags:
  - cryptography
  - hashing
  - construction
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Merkle-Damgård Construction

> [!info]+ Key idea
>
> Merkle-Damgård builds a hash for arbitrary-length messages by repeatedly applying a fixed-size compression function to one padded block at a time. It gives a clean collision-resistance proof, but its chaining structure enables length-extension attacks, which is why newer designs use a sponge or a tree instead.

## Historical background

Ralph Merkle and Ivan Damgård independently published this construction in 1979. Their insight was that a compression function (a function that maps a fixed-size state and a fixed-size message block to a smaller fixed-size output) could be extended into a full hash for messages of any length.

The construction became the standard design for nearly thirty years. MD4, MD5, SHA-0, SHA-1, the SHA-2 family, RIPEMD, and many other algorithms are Merkle-Damgård hashes. Its dominance came from a valuable theorem: if the compression function is collision resistant, the resulting hash is collision resistant. That reduced the hard problem of designing a variable-length hash to the easier problem of designing a fixed-size compression function.

The same structure eventually exposed weaknesses. Length extension follows directly from exposing the chaining value as the digest. Multicollisions and long-message second-preimage attacks exploit the sequential block-by-block processing. These issues are properties of the construction, not necessarily of the compression function.

## The construction step by step

The hash uses a compression function $f$ with two inputs:

\[
CV_{i+1} = f(CV_i, M_i)
\]

Here $CV_i$ is the chaining value (the current state) of $n$ bits, and $M_i$ is the $i$-th message block of $b$ bits, with $b > n$. The initial chaining value $CV_0$ is a fixed constant called the initialization vector, or IV.

For a message of $t$ blocks, the computation is:

\[
CV_0 = IV
\]
\[
CV_{i+1} = f(CV_i, M_i) \quad \text{for } i = 0, 1, \ldots, t-1
\]
\[
H(m) = CV_t
\]

In many algorithms a finalization step $g$ is applied, so $H(m) = g(CV_t)$. For SHA-2 the finalization is essentially the identity. For some designs it is a stronger mixing step.

The diagram below shows the chain.

```mermaid
flowchart LR
    IV["Initial value IV"] --> F0["Compression f"]
    M0["Padded block M0"] --> F0
    F0 --> C1["Chaining value CV1"]
    C1 --> F1["Compression f"]
    M1["Padded block M1"] --> F1
    F1 --> C2["Chaining value CV2"]
    C2 --> FN["Compression f"]
    MT["Padded block Mt"] --> FN
    FN --> DIG["Digest H of message"]
```

Each block influences every later chaining value. Changing one early bit therefore propagates through all remaining blocks, which is the diffusion mechanism behind the avalanche effect.

## Padding in Merkle-Damgård hashes

The construction requires the message to be an exact multiple of the block length. Padding solves that problem and also removes ambiguity.

For MD5, SHA-1, and SHA-256, the padding rule is:

1. Append a single bit 1, which in byte-oriented implementations is the byte `0x80`.
2. Append as many zero bits as needed to make the length congruent to a specific value modulo the block size. For SHA-256 with 512-bit blocks, this means the current length must be 56 bytes modulo 64, leaving eight bytes for the length field.
3. Append the original message length as a 64-bit big-endian integer. For SHA-512, which uses 1024-bit blocks, the length field is 128 bits.

This rule has three purposes. First, it fills the last block. Second, the 1 bit marks the end of the message so that trailing zeros in the data cannot be confused with padding. Third, the length field prevents two different messages with different lengths from producing the same padded input.

The length field is also essential to the security proof. Without it, an attacker could append a block and find a collision in the shorter message that carries over to the longer one.

In SHA-256, a message of length $L$ bytes is padded to a multiple of 64 bytes. The number of padding bytes is:

\[
\text{pad length} = (56 - (L + 1) \bmod 64) \bmod 64 + 1 + 8
\]

The exact formula is less important than the idea: 1 marker byte, enough zeros, and a fixed-length encoding of the original length. See [[Padding-in-Hash-Functions]] for a full treatment.

## Why the construction is collision preserving

The security proof is a reduction. Suppose an attacker can find two different padded messages $M$ and $M'$ with $H(M) = H(M')$. Trace the two executions backwards through the compression function. If their final chaining values are equal but their last blocks differ, then those last blocks form a collision in $f$. If the last blocks are also equal, move one step backwards. Because the last blocks of $M$ and $M'$ carry the original length, two messages of different lengths cannot have identical final blocks, so the process must eventually find a compression-function collision.

Therefore, if $f$ is collision resistant, no efficient attacker can find a collision in $H$. This is why designers focused on the compression function.

The same theorem does not cover preimage resistance as cleanly, and it says nothing about second-preimage resistance for long messages. Those require separate analysis.

## Length extension

Length extension is the most important practical weakness. Because the final chaining value is published as the digest, an attacker who knows $H(m)$ and the length of $m$ effectively knows the internal state after processing all padded blocks of $m$.

Consider a server that computes a tag as $H(secret \parallel message)$ and sends both the tag and the message. An attacker who knows the tag and the message length can:

1. Reconstruct the padding that the server appended after the message.
2. Start a new hash computation with the chaining value set to the known tag.
3. Feed in the padding followed by a chosen suffix.
4. Obtain $H(secret \parallel message \parallel padding \parallel suffix)$ without knowing the secret.

The attacker has produced a valid tag for an extended message. If the server's authentication check is a plain hash of a secret prefix, the check passes.

This is why secret-prefix MACs are insecure with MD5, SHA-1, and SHA-2. HMAC avoids the problem by using two nested hash operations with different pads, so the exposed digest is not the chaining state of the inner computation in a usable form. See [[HMAC]] in the MAC section of this module.

SHA-3 and BLAKE3 are not vulnerable to length extension because their final output is not the raw chaining state: SHA-3 squeezes only the rate part of a sponge state and keeps the capacity hidden, while BLAKE3 finalizes each output block.

## A toy demonstration of length extension

The following code implements a deliberately small Merkle-Damgård hash. Its compression function uses SHA-256 internally for convenience, but the construction and the attack are the point. The output is educational only and is not a secure hash.

```python
import hashlib

BS = 8
IV = b"\x00" * 8

def f(cv: bytes, block: bytes) -> bytes:
    return hashlib.sha256(cv + block).digest()[:BS]

def pad_for(length: int) -> bytes:
    p = b"\x80"
    while (length + len(p)) % BS != 0:
        p += b"\x00"
    return p + length.to_bytes(BS, "big")

def md_hash(message: bytes) -> bytes:
    padded = message + pad_for(len(message))
    cv = IV
    for i in range(0, len(padded), BS):
        cv = f(cv, padded[i:i + BS])
    return cv

secret = b"secretmsg"
suffix = b"ADMIN"

known_digest = md_hash(secret)
pad_secret = pad_for(len(secret))
forged_message = secret + pad_secret + suffix
true_digest = md_hash(forged_message)

total = len(forged_message)
extension_tail = suffix + pad_for(total)
cv = known_digest
for i in range(0, len(extension_tail), BS):
    cv = f(cv, extension_tail[i:i + BS])

print("known digest:    ", known_digest.hex())
print("padding secret:  ", pad_secret.hex())
print("extension tail:  ", extension_tail.hex())
print("true digest:     ", true_digest.hex())
print("extended digest: ", cv.hex())
print("match:           ", cv == true_digest)
```

Objective: show that an attacker who knows only `known_digest` and the secret's length can compute the digest of an extended message. Dependencies: Python 3.11, standard library only. `pad_for` builds the 1-bit marker, zeros, and length field. The loop after `extension_tail` starts from the known digest instead of the IV, which is exactly the attacker's advantage.

Verified output on Python 3.11:

```text
known digest:    4ed3855144318428
padding secret:  800000000000000000000000000009
extension tail:  41444d494e800000000000000000001d
true digest:     98dcfe5d4e900633
extended digest: 98dcfe5d4e900633
match:           True
```

The extended digest equals the digest of the forged message, even though the attacker never used `secret` after obtaining the first digest. With a real hash the same logic applies, with larger blocks and a longer length field.

> [!warning]+ Authorized use only
>
> This demonstration operates on bytes created inside the script. Length-extension techniques must only be studied in local labs or authorized tests, never against systems you do not own.

## Other structural weaknesses

Multicollisions. Joux showed in 2004 that if you can find one collision, you can find $2^t$ messages that all hash to the same value with only about $t$ times the work. This breaks naive constructions that concatenate two independent hashes hoping to double collision security.

Long-message second preimages. A message of $2^k$ blocks offers many intermediate chaining values as targets. An attacker can find a block that maps one intermediate value to another with about $2^{n-k}$ work, below the generic $2^n$. This is discussed in [[Second-Preimage-Resistance]].

Narrow pipe. When the chaining value equals the output length, the internal state is no larger than the digest. Wide-pipe designs use a larger internal state to make internal collisions harder. BLAKE2 uses a wider state than its shortest output option.

These weaknesses motivated the HAIFA framework and the sponge construction. HAIFA feeds a block counter and message length into every compression call, preventing the simple extension trick. Sponge functions hide part of their state.

## SHA-2 as a Merkle-Damgård hash

SHA-256 uses a 256-bit chaining value and 512-bit blocks. Its compression function consists of 64 rounds driven by a message schedule derived from the block; SHA-512 uses a 512-bit chaining value, 1024-bit blocks, and 80 rounds. The constants are derived from irrational numbers, which provides nothing mystical but does make them fixed, reproducible, and free of hidden structure.

The compression function itself is strong enough that SHA-2 remains recommended despite the construction's known weaknesses. Length extension is avoided in protocols by using HMAC rather than bare hashes. The details are in [[SHA-2]].

## Comparing constructions

| Feature | Merkle-Damgård | Sponge | Merkle tree |
|---|---|---|---|
| Processing | Sequential blocks | Absorb then squeeze | Parallel branches |
| Output derived from | Final chaining value | Rate part of state | Tree root |
| Length extension | Vulnerable | Resistant | Resistant |
| Variable output | No, without changes | Native | Native in BLAKE3 |
| Parallel hashing | No | No | Yes |
| Examples | MD5, SHA-1, SHA-2 | SHA-3, SHAKE | BLAKE3 |

The tree design is described in [[BLAKE3]], the sponge in [[Sponge-Construction]].

## Common mistakes

Forgetting the length field when implementing Merkle-Damgård padding creates ambiguities and breaks the proof.

Assuming the collision-resistance proof also guarantees length-extension resistance. It does not.

Using SHA-256 in a secret-prefix MAC. Use HMAC.

Assuming truncating a Merkle-Damgård digest fixes length extension. It does not; the remaining digest is still a usable chaining state.

Assuming all hashes work this way. SHA-3 and BLAKE3 do not.

## Summary

Merkle-Damgård converts a fixed-size compression function into a variable-length hash by chaining block outputs and appending padding that includes the message length. Its theorem guarantees collision resistance if the compression function has it. Its sequential structure, however, exposes the chaining value as the digest, which enables length-extension attacks and other structural issues. SHA-2 remains secure when used correctly, but HMAC is required for keyed use, and newer designs prefer sponge or tree constructions.

## A fully worked padding example

It helps to walk through one concrete padding case for SHA-256. Take a message of 55 bytes. The block size is 64 bytes, and the length field occupies the last 8 bytes of a block.

Appending the `0x80` marker gives 56 bytes. The zeros count is $(56 - ((55 + 1) \bmod 64)) \bmod 64 = (56 - 56) \bmod 64 = 0$, so no zero bytes are needed. The 8-byte length field follows immediately: `0000000000000037` in hexadecimal, because 55 decimal is 0x37. The padded message is exactly 64 bytes, one block.

Now take a message of 56 bytes. After the marker the length is 57 bytes, and the formula gives $(56 - ((56 + 1) \bmod 64)) \bmod 64 = (56 - 57) \bmod 64 = 63$. So 63 zero bytes are appended, bringing the total to 120 bytes before the length field, and the length field makes 128 bytes, or two full blocks. One extra block is needed for what seems like a single extra byte of message.

This boundary case is a classic implementation bug. A developer who tests only short and medium messages may miss it. The Python helper in [[Padding-in-Hash-Functions]] prints both cases.

## Variants and hardening attempts

Several designs modify the Merkle-Damgård idea to remove its weaknesses.

HAIFA adds a block counter and a final-block flag to every compression call. Because the counter changes for each block, an attacker who knows the final digest cannot reproduce the inputs needed to extend the hash. BLAKE2 follows this approach.

The wide-pipe variant uses an internal state larger than the output. A hash with a 512-bit internal state and a 256-bit output makes internal collisions much harder, which improves resistance to multicollisions and long-message second-preimage attacks.

Enveloped Merkle-Damgård applies a separate permutation or compression at the end, so the published digest is no longer the raw chaining value. This blocks the simplest length-extension attack.

Prefix-free encoding places an unambiguous code of the message length at the front, making different messages produce different initial states. This avoids some of the ambiguity that padding must otherwise handle.

Each of these modifications helps, but the sponge and tree constructions address the structural issues more directly. That is why SHA-3 and BLAKE3 use them.

## The proof idea in more detail

The reduction from compression-function collisions to hash collisions is worth stating carefully.

Assume an attacker outputs two different padded messages $M$ and $M'$ with $H(M) = H(M')$. Consider the last blocks. If the last blocks differ, then two different inputs to the compression function produced the same output, because the chaining values were equal. That is a compression-function collision.

If the last blocks are identical, move to the previous block. The chaining values entering the last block must also be equal, because applying the same compression function to the same block and getting the same output implies equal inputs. Continue backward until a differing block is found. Such a block must exist because the messages are different.

The length field ensures that two messages of different lengths cannot have identical final blocks. Without it, the backward walk could fail with one message being a prefix of the other. This is why the length field is part of the security proof rather than merely a convenience.

The proof says nothing about preimage resistance or length extension. A construction can satisfy the collision theorem and still be unusable as a MAC. This is an important limitation of reductions: they prove exactly what they claim, and nothing more.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [RFC 1321: The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321) — R. Rivest, IETF, April 1992. Accessed 2026-11-24.
- [RFC 2104: HMAC - Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, and R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [RFC 4270: Attacks on Cryptographic Hashes in Internet Protocols](https://www.rfc-editor.org/rfc/rfc4270) — P. Hoffman and B. Schneier, IETF, November 2005. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
