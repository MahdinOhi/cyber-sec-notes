---
title: HMAC
aliases:
  - Hash-based Message Authentication Code
  - Keyed-Hash Message Authentication Code
tags:
  - cryptography
  - hashing
  - mac
  - hmac
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# HMAC

> [!info]+ Key idea
>
> HMAC turns an ordinary cryptographic hash into a secure MAC by hashing twice, with a key-derived inner pad and a key-derived outer pad. The nested structure defeats length-extension attacks and is the reason HMAC-SHA-256 remains one of the most trusted authentication primitives in use.

HMAC stands for Hash-based Message Authentication Code. It was specified by Krawczyk, Bellare, and Canetti in 1996 and published as RFC 2104 in 1997. The design was a response to a wave of broken keyed-hash schemes in the 1990s, when developers routinely wrote constructions such as $H(K \parallel m)$ and assumed they inherited the hash function's security. They do not, because Merkle-Damgård hashes allow length extension. HMAC was designed so that its security can be proved from the compression function of the hash, without requiring the hash function itself to be collision resistant in the usual sense.

Today HMAC appears in TLS Finished messages, IPsec, SNMPv3, JSON Web Tokens, cloud API signatures, and as the pseudorandom function inside PBKDF2 and HKDF. Understanding HMAC is therefore a prerequisite for [[PBKDF2]], [[HKDF]], [[Hash-Based-Authentication]], and much of [[Password-Storage-Design]].

## The construction

Let $H$ be a cryptographic hash function with block size $B$ bytes and output length $L$ bytes. For SHA-256, $B = 64$ and $L = 32$. For SHA-512, $B = 128$ and $L = 64$. For SHA-3-256, $B = 136$ and $L = 32$. Let $K$ be the secret key and $m$ the message.

Define a normalised key $K'$ as follows. If the key is longer than $B$ bytes, replace it with $H(K)$, which gives an $L$-byte string. Then append zero bytes until the result is exactly $B$ bytes long:

$$
K' = \begin{cases}
K \parallel 0^{\,B - |K|} & \text{if } |K| \le B \\
H(K) \parallel 0^{\,B - L} & \text{if } |K| > B
\end{cases}
$$

Here $|K|$ is the byte length of the key, $0^{n}$ denotes $n$ zero bytes, and $\parallel$ denotes concatenation. Note that for a long key we must have $L \le B$, which holds for all standard hash functions.

Define two fixed padding constants:

$$
\text{ipad} = \texttt{0x36} \text{ repeated } B \text{ times}
$$

$$
\text{opad} = \texttt{0x5c} \text{ repeated } B \text{ times}
$$

The bytes 0x36 and 0x5c were chosen as arbitrary distinct patterns with different bit patterns from each other; their exact values are not cryptically special, but they must be fixed and different so that the inner and outer computations use unrelated inputs.

The HMAC tag is then:

$$
\operatorname{HMAC}(K,m) = H\bigl((K' \oplus \text{opad}) \parallel H\bigl((K' \oplus \text{ipad}) \parallel m\bigr)\bigr)
$$

Each variable is now defined: $K'$ is the normalised $B$-byte key, $\oplus$ is bitwise exclusive-or applied byte by byte, $\text{ipad}$ and $\text{opad}$ are the $B$-byte constants above, $m$ is the message of arbitrary length, and $H$ is the chosen hash function. The inner hash processes the message; the outer hash processes the inner result. The output is $L$ bytes long.

The same construction is often written in a compact two-line form:

$$
\operatorname{HMAC}(K,m) = H\bigl((K' \oplus \text{opad}) \parallel \text{inner}\bigr)
$$

$$
\text{inner} = H\bigl((K' \oplus \text{ipad}) \parallel m\bigr)
$$

### Step-by-step processing

```mermaid
flowchart TD
    K["Secret key K"] --> LEN{"Key longer than block size B?"}
    LEN -->|yes| HASHK["K prime equals H of K padded with zeros to B bytes"]
    LEN -->|no| PADK["K prime equals K padded with zeros to B bytes"]
    HASHK --> IP["XOR K prime with ipad"]
    PADK --> IP
    HASHK --> OP["XOR K prime with opad"]
    PADK --> OP
    MSG["Message m"] --> CONCATIN["Prefix message with inner pad"]
    IP --> CONCATIN
    CONCATIN --> INNER["Inner hash: H of inner pad plus m"]
    INNER --> CONCATOUT["Prefix inner digest with outer pad"]
    OP --> CONCATOUT
    CONCATOUT --> OUTER["Outer hash: H of outer pad plus inner digest"]
    OUTER --> TAG["HMAC tag, L bytes"]
```

The diagram shows why HMAC is sometimes described as "hash the key, then hash the key again". The message only ever enters the inner hash. The outer hash never sees the message directly; it sees only a fixed-length inner digest together with a key-masked prefix. An attacker who wants to append data to a message would have to recompute the inner hash from the beginning, which requires knowing $K'$.

## A worked numerical illustration

Real HMAC uses 64-byte or 128-byte blocks, so a fully manual calculation is impractical. A small educational example with a 4-byte block makes the mechanics visible. Treat this as a teaching model only: a 4-byte block and a 4-byte tag are completely insecure.

Take $B = 4$, a toy hash $H$ with 4-byte output, key $K = \texttt{a1 b2 c3}$ (3 bytes), and message $m = \texttt{hello}$. The normalised key is $K' = \texttt{a1 b2 c3 00}$. With $\text{ipad} = \texttt{36 36 36 36}$:

$$
K' \oplus \text{ipad} = \texttt{a1 b2 c3 00} \oplus \texttt{36 36 36 36} = \texttt{97 84 f5 36}
$$

The inner input is therefore $\texttt{97 84 f5 36 68 65 6c 6c 6f}$, where the last five bytes are the ASCII bytes of "hello". Suppose the toy hash produces the 4-byte inner digest $\texttt{1d 2e 3f 40}$. With $\text{opad} = \texttt{5c 5c 5c 5c}$:

$$
K' \oplus \text{opad} = \texttt{a1 b2 c3 00} \oplus \texttt{5c 5c 5c 5c} = \texttt{fd ee 9f 5c}
$$

The outer input is $\texttt{fd ee 9f 5c 1d 2e 3f 40}$, and the final tag is $H$ of that 8-byte string. The point of the exercise is structural: the key appears twice, masked by two different constants, and the message appears only once, inside the inner hash. Real HMAC-SHA-256 follows exactly the same pattern with $B=64$ and a real compression function.

## Why HMAC resists length extension

A Merkle-Damgård hash processes a message in blocks and produces as its final output the internal chaining state after the last block, with padding applied. An attacker who knows $H(x)$ for an unknown prefix $x$ can often reconstruct enough of the internal state to continue hashing additional blocks, producing a valid digest for $x \parallel \text{suffix}$ without knowing $x$. Applied to the naive construction $H(K \parallel m)$, the attacker needs only one observed tag and can append data to the message.

HMAC blocks this in two ways. First, the inner hash's input begins with $K' \oplus \text{ipad}$, a full block that the attacker does not know. Even if the attacker observes the inner digest indirectly, the outer hash consumes it as data, not as a chaining state. Second, and more fundamentally, the outer hash starts from its own key-masked prefix $K' \oplus \text{opad}$. To extend the final HMAC output, an attacker would need to know the internal state of the outer hash after processing that hidden prefix, which is equivalent to knowing the key-masked block.

The design also resists a "collision attack on the inner hash" better than a single hash would. The published security analysis shows that HMAC remains secure even if the underlying hash function is not fully collision resistant, provided its compression function behaves like a pseudorandom function. This was a major reason HMAC survived while other keyed-hash constructions were abandoned. SHA-3, being a sponge construction, is not vulnerable to length extension in the first place, but HMAC-SHA-3 is still specified and widely supported for consistency; see [[Sponge-Construction]] and [[SHA-3]].

## Security properties and parameters

The standard security claim for HMAC is that it is a secure pseudorandom function and a secure MAC when the underlying compression function is a good pseudorandom function. Concretely, forging a tag for a new message requires roughly $2^{L}$ operations for an $L$-byte output (so $2^{256}$ for HMAC-SHA-256), assuming the key is unknown and the hash has no structural weakness.

Key length should be at least the hash output length, and 32 bytes is a common choice for HMAC-SHA-256. RFC 2104 recommends a key length of at least $L$ bytes. Longer keys are hashed down to $L$ bytes first, so there is no benefit to using a 256-byte HMAC key over a 32-byte one. The security is bounded by the hash output size, not the input key size.

Tag length should be at least 16 bytes (128 bits) for new systems. Truncating HMAC output is permitted by many protocols, but each 8 bits removed multiplies forgery probability by 256. Some legacy protocols use 12-byte or 8-byte HMAC tags, which are marginal in high-throughput settings.

Key separation matters. A key used for HMAC should not be reused for encryption or for a different protocol. TLS derives separate keys for each direction and each purpose using [[HKDF]], precisely so that a MAC key never appears in another role.

## Using HMAC in Python

Python's standard library includes `hmac`, so no third-party package is needed.

```python
import hashlib
import hmac
import secrets

# Objective: compute and verify an HMAC-SHA-256 tag.
# Dependencies: Python 3.11+ standard library. No installation needed.

key = secrets.token_bytes(32)          # 256-bit random key from a CSPRNG
message = b"GET /report?id=42 HTTP/1.1"

tag = hmac.new(key, message, hashlib.sha256).digest()
print(tag.hex())                       # 64 hex characters, 32 bytes

# Verification uses a constant-time comparison.
received = tag
is_valid = hmac.compare_digest(received, tag)
print(is_valid)                        # True
```

The function `hmac.new(key, msg, digestmod)` accepts a bytes-like key, an optional initial message, and a hash constructor such as `hashlib.sha256`. Calling `.digest()` returns raw bytes; `.hexdigest()` returns a hexadecimal string. The message may be supplied incrementally with `.update()` for streaming, which avoids holding large files in memory:

```python
def file_hmac(path: str, key: bytes) -> bytes:
    mac = hmac.new(key, digestmod=hashlib.sha256)
    with open(path, "rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            mac.update(chunk)
    return mac.digest()
```

Common errors include passing a string instead of bytes (which raises a `TypeError`), using the hash constructor without parentheses as `digestmod=hashlib.sha256` (correct) rather than calling it, and comparing tags with `==` instead of `hmac.compare_digest`. Never use Python's `random` module to generate keys; `secrets.token_bytes` draws from the operating system's cryptographically secure generator, as discussed in [[Secure-Random-Number-Generation]].

The example above is production-safe for the computation itself, but a real protocol must also decide how the key is established, how tags are transported, how replay is prevented, and how verification failures are logged without leaking information. HMAC alone does not solve those problems.

## HMAC in standards and protocols

RFC 2104 defines HMAC generically over any iterative hash. FIPS 198-1, the NIST Keyed-Hash Message Authentication Code standard, specifies the same construction for federal use. RFC 4231 provides official test vectors for HMAC-SHA-224, -256, -384, and -512, which are the correct vectors to use when validating an implementation. Do not invent expected outputs; use the published vectors and record which implementation and version produced your results.

In TLS 1.3, HMAC is used inside the HKDF construction for key schedule derivation (RFC 5869, RFC 8446), and the Finished message uses a MAC keyed with a derived finished key over the transcript hash. IPsec ESP with HMAC-SHA-256 is a common authentication choice. PBKDF2 uses HMAC as its pseudorandom function, so an HMAC implementation is a prerequisite for password hashing; see [[PBKDF2]] and [[Key-Derivation-Functions]].

## Limitations

HMAC inherits the speed of the underlying hash, which is deliberately fast. That is ideal for message authentication but wrong for password storage, where slowness is the defence. Using HMAC directly to hash passwords is a serious mistake; use Argon2id, scrypt, bcrypt, or PBKDF2 instead, as explained in [[Password-Hashing]].

HMAC is deterministic, so identical messages produce identical tags. In contexts where tag equality reveals information, such as certain token systems, this may be undesirable and a KDF with a random salt should be considered.

HMAC requires a shared secret. It cannot provide public verification or non-repudiation; for that, use a digital signature as discussed in [[MAC-vs-Digital-Signature]].

Finally, the security of HMAC depends on the hash function having no practical collision or compression-function weakness. MD5-based HMAC has been analysed and is not known to be trivially forgeable, but MD5 itself is broken and should not be used in new systems. Use HMAC-SHA-256 or HMAC-SHA-3.

## Summary

HMAC applies a secret key twice, once as an inner pad and once as an outer pad, around a standard hash function. The formula $\operatorname{HMAC}(K,m)=H((K'\oplus\text{opad})\parallel H((K'\oplus\text{ipad})\parallel m))$ captures a design that defeats length extension, supports arbitrary message lengths, and reduces its security to the compression function of the hash. It is available in Python's `hmac` module, is standardised in RFC 2104 and FIPS 198-1, and underpins PBKDF2, HKDF, and TLS. Verify tags with `hmac.compare_digest`, use at least a 128-bit tag and a 128-bit key, and do not use HMAC as a password hashing function.

## Official test vectors

RFC 4231 provides conformance vectors for HMAC-SHA-224, -256, -384, and -512. Test Case 1 uses a 20-byte key of `0b` repeated and the ASCII data `Hi There`. The published results are:

```text
HMAC-SHA-224 = 896fb1128abbdf196832107cd49df33f47b4b1169912ba4f53684b22
HMAC-SHA-256 = b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7
HMAC-SHA-384 = afd03944d84895626b0825f4ab46907f15f9dadbe4101ec682aa034c7cebc59cfaea9ea9076ede7f4af152e8b2fa9cb6
HMAC-SHA-512 = 87aa7cdea5ef619d4ff0b4241a1d6cb02379f4e2ce4ec2787ad0b30545e17cdedaa833b7d6b8a702038b274eaea3f4e4be9d914eeb61f1702e696c203a126854
```

Test Case 6 uses a 131-byte key of `aa` bytes, which is longer than the 128-byte block size of SHA-384 and SHA-512, so it exercises the rule that long keys are hashed first. Data is the ASCII string `Test Using Larger Than Block-Size Key - Hash Key First`. The published HMAC-SHA-256 result is:

```text
60e431591ee0b67f0d8a26aacbf5b77f8e0bc6213728c5140546040f0ee37f54
```

These values are quoted from RFC 4231, not invented. A conformance test should iterate over all seven RFC cases and all four hash functions. Test Case 5 exercises 128-bit truncation, and Test Cases 6 and 7 exercise long keys and long data.

```python
import hashlib
import hmac

key = bytes.fromhex("0b" * 20)
data = b"Hi There"
expected = "b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7"
actual = hmac.new(key, data, hashlib.sha256).hexdigest()
assert actual == expected
```

This assertion should pass on any conforming implementation. If it fails, check byte order, key encoding, and that the digestmod is a hash constructor rather than a computed digest.

## Security proof intuition

The published security analysis of HMAC does not assume the hash function is collision resistant in the usual sense. Instead it treats the compression function as a pseudorandom function keyed by the chaining value. Because the inner and outer hash each begin with a full block derived from the secret key, the attacker sees only inputs to a PRF whose key they do not know.

The analysis considers two cases. If the compression function is a good PRF, then forging an HMAC tag requires either distinguishing it from random or finding a collision in a keyed setting, both of which require work exponential in the output length. If the compression function is merely collision resistant but not pseudorandom, a weaker bound still holds, showing that HMAC does not collapse when a hash has some structure. This is why HMAC-SHA-1 remained defensible long after plain SHA-1 was deprecated, though new systems should not rely on that fact.

A useful way to remember the structure is that the inner hash "keyed-hashes the message" and the outer hash "keyed-hashes the inner digest". An attacker who wants to extend a message would need to continue the inner hash, but the inner digest is fed to the outer hash as data, not as a chaining state. An attacker who wants to extend the outer computation would need the hidden state after the outer pad, which is equivalent to knowing the key.

## HMAC with different hash functions

HMAC is parameterised by a hash function, and the security is bounded by that function's output length. HMAC-SHA-256 produces 32 bytes and is the most widely supported choice. HMAC-SHA-384 and HMAC-SHA-512 produce 48 and 64 bytes and are useful when a larger tag or a 64-bit security level against collisions is wanted. HMAC-SHA-3 works with the sponge construction and is approved by FIPS 202; see [[SHA-3]].

Block size matters for key normalisation. SHA-256 uses 64-byte blocks, SHA-384 and SHA-512 use 128-byte blocks, and SHA3-256 uses 136-byte blocks. A key longer than the block size is hashed first, so a 64-byte key is treated differently by HMAC-SHA-256 and HMAC-SHA-512. This is one reason a MAC key should be used with exactly one specified hash function and never reused across algorithms.

For SHA-3 there is also a native keyed mode. NIST SP 800-185 defines KMAC, which absorbs the key and a domain-separation string directly into the sponge. KMAC offers variable-length output and clean domain separation, and it is preferred over HMAC-SHA-3 in systems already using the SHA-3 family. [[Keyed-Hashing]] introduces KMAC in more detail.

## Performance and implementation considerations

HMAC costs roughly two hash computations plus a small amount of setup. For a long message, the dominant cost is the message hash itself, so HMAC is nearly as fast as hashing the message. For short messages, the two padded block operations dominate, and the cost is about twice that of a single hash of a short input.

Implementation choices that matter in practice:

- Use the library's HMAC function rather than composing two hash calls manually. The library handles key normalisation and avoids accidental reuse of mutable state.
- Precompute the key-masked pads if an implementation must process very many short messages with the same key. This is what high-performance libraries do internally. Do not implement this optimisation yourself unless the library lacks it.
- For streaming, call `.update()` repeatedly and `.digest()` once at the end. Never finalise and then add more data.
- For network protocols, define the canonical byte representation of the message before hashing. Hashing a parsed structure rather than the original bytes invites canonicalisation attacks.
- When comparing tags, use `hmac.compare_digest`. An ordinary `==` is a timing side channel; see [[Timing-Safe-Comparison]].

HMAC is also the internal engine of two important KDFs. PBKDF2 applies HMAC repeatedly to slow down password guessing; see [[PBKDF2]]. HKDF uses HMAC in its extract and expand stages to derive keys from high-entropy secrets; see [[HKDF]]. The fact that one primitive supports both a fast MAC and a slow KDF illustrates why the surrounding construction, not the primitive alone, determines security.

## Pitfalls specific to HMAC

Using a random tag length on a per-message basis complicates comparison and can enable truncation attacks if the verifier is flexible. Fix the tag length in the protocol.

Treating the HMAC key as a string in a configuration file invites encoding bugs. Keys are bytes. If a key must be text-encoded, use base64 or hex and decode explicitly before calling `hmac.new`.

Reusing one key for HMAC in two protocols allows cross-protocol confusion. Derive separate keys with HKDF and distinct `info` labels, or at minimum include a protocol identifier in the authenticated message.

Logging the HMAC key, or a valid tag that an attacker can replay, is a serious operational error. Log key identifiers and tag verification outcomes, not the secrets themselves.

Finally, do not use HMAC to store passwords. It is fast, so an attacker with a stolen database can test guesses at enormous speed. Use Argon2id, scrypt, bcrypt, or PBKDF2; see [[Password-Hashing]].

## References

- [RFC 2104: HMAC: Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — H. Krawczyk, M. Bellare, R. Canetti, IETF, February 1997. Accessed 2026-11-24.
- [FIPS 198-1: Keyed-Hash Message Authentication Code](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — NIST, July 2008. Accessed 2026-11-24.
- [RFC 4231: Identifiers and Test Vectors for HMAC-SHA-224, HMAC-SHA-384, and HMAC-SHA-512](https://www.rfc-editor.org/rfc/rfc4231) — M. Eronen, IETF, December 2005. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — H. Krawczyk, P. Eronen, IETF, May 2010. Accessed 2026-11-24.
- [Keying Hash Functions for Message Authentication](https://www.iacr.org/archive/crypto1996/Krawczyk96.ps) — H. Krawczyk, M. Bellare, R. Canetti, CRYPTO 1996, LNCS 1109, 1996. Accessed 2026-11-24.
- [Python `hmac` module documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, August 2015. Accessed 2026-11-24.
