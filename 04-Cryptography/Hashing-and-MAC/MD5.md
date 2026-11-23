---
title: MD5
aliases:
  - Message Digest 5
  - RFC 1321
tags:
  - cryptography
  - hashing
  - deprecated
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# MD5

> [!info]+ Key idea
>
> MD5 is a 128-bit hash published in 1992 that was once ubiquitous but is now unusable for collision resistance. Practical collisions and chosen-prefix collisions made signature forgery possible, and RFC 6151 and NIST guidance deprecate it for security use.

## History

Ronald Rivest designed MD5 in 1991 as a successor to MD4, which had been broken shortly after its publication. The algorithm was published as RFC 1321 in April 1992. It produces a 128-bit digest and quickly became the default hash for checksums, digital signatures, password databases, and TLS certificates.

Early suspicion focused on the compression function. Pseudo-collisions were described in 1993, and Dobbertin demonstrated collisions for the compression function with a chosen initial value in 1996. The decisive break came in 2004, when Xiaoyun Wang and colleagues found collisions in the full MD5 hash. Their techniques were published at EUROCRYPT 2005 and rapidly improved.

By 2007, chosen-prefix collisions were practical, and in 2008 researchers used MD5 collisions to create a rogue CA certificate that appeared to be signed by a legitimate certificate authority. The Flame malware in 2010 used MD5 collisions to forge Microsoft code-signing certificates. These were real-world security failures, not laboratory curiosities.

RFC 6151, published in 2011, formally updated the security considerations for MD5 and stated that MD5 is no longer acceptable where collision resistance is required. New protocol designs should not include MD5-based ciphersuites. HMAC-MD5 was considered less urgent to replace at the time, though the RFC recommended HMAC-SHA256 for new designs.

Today MD5 remains useful only as a non-security checksum, for example to detect accidental file corruption when no adversary is involved, and for interoperability with legacy systems. It must never be used for signatures, certificates, security-sensitive integrity checks, or password storage.

## Design overview

MD5 processes 512-bit blocks and maintains a 128-bit state, stored as four 32-bit words labelled A, B, C, and D. The initial values are fixed constants:

\[
A = \texttt{0x67452301}, \quad B = \texttt{0xefcdab89}, \quad
C = \texttt{0x98badcfe}, \quad D = \texttt{0x10325476}
\]

These words are written in little-endian convention in the original specification, which is a frequent source of confusion when comparing implementations.

The message is padded so its length is 64 bytes modulo 64, then the original length is appended as a 64-bit little-endian integer. This is the standard Merkle-Damgård padding described in [[Padding-in-Hash-Functions]], with the byte order differing from SHA-2.

The compression function runs 64 steps grouped into four rounds of 16 steps. Each step updates one of the four words using the others, a message word, a constant, and a rotation:

\[
F \leftarrow F + (A + g(B, C, D) + M_i + K_j) \lll s_j
\]

Here $F$ is the word being updated, $g$ is one of four nonlinear functions, $M_i$ is a 32-bit word from the current message block, $K_j$ is a constant, and $\lll s_j$ is a left rotation by $s_j$ bits. Addition is modulo $2^{32}$.

The four round functions are:

\[
F(B,C,D) = (B \land C) \lor (\neg B \land D)
\]
\[
G(B,C,D) = (D \land B) \lor (\neg D \land C)
\]
\[
H(B,C,D) = B \oplus C \oplus D
\]
\[
I(B,C,D) = C \oplus (B \lor \neg D)
\]

The constants $K_j$ are derived from the sine function:

\[
K_j = \lfloor 2^{32} \cdot |\sin(j+1)| \rfloor
\]

for $j = 0$ to $63$, with $j$ in radians. This produces 64 apparently random constants that are fully specified by the standard. The rotation amounts $s_j$ are a fixed pattern chosen by the designer.

The diagram shows the structure.

```mermaid
flowchart LR
    IV["Initial A B C D"] --> R1["Round 1: 16 steps using F"]
    MSG["512-bit message block"] --> R1
    R1 --> R2["Round 2: 16 steps using G"]
    R2 --> R3["Round 3: 16 steps using H"]
    R3 --> R4["Round 4: 16 steps using I"]
    R4 --> ADD["Add to previous state"]
    ADD --> OUT["128-bit chaining value"]
```

After all blocks, the four words are serialized in little-endian order to form the 16-byte digest.

## Design goals and why they failed

MD5 was designed to be fast and to resist known attacks of the early 1990s. Its round functions and message word ordering were chosen to make differential attacks difficult. At the time, 128 bits seemed ample: birthday collision search would require $2^{64}$ operations.

The attacks succeeded because MD5's round structure allows certain differential paths to hold with much higher probability than random chance. Wang's method constructs a collision by finding message differences that cancel through all four rounds. Later refinements made the search extremely fast, and chosen-prefix variants let an attacker connect two arbitrary document prefixes.

The important lesson is that good avalanche behavior and a long enough output are not sufficient. The internal structure must also resist differential cryptanalysis. SHA-1, built along similar lines, eventually failed for the same general reason.

## Official test vectors

RFC 1321 includes a test suite. The following vectors were verified with Python 3.11 `hashlib.md5` and match the RFC:

```text
MD5("")                         = d41d8cd98f00b204e9800998ecf8427e
MD5("a")                        = 0cc175b9c0f1b6a831c399e269772661
MD5("abc")                      = 900150983cd24fb0d6963f7d28e17f72
MD5("message digest")           = f96b697d7cb7938d525a2f31aaf161d0
MD5("abcdefghijklmnopqrstuvwxyz") = c3fcd3d76192e4007dfb496cca67e13b
MD5("ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789")
                                = d174ab98d277d9f5a5611c2c9f419d9f
MD5("1234567890" repeated 8 times)
                                = 57edf4a22be3c955ac49da2e2107b67a
```

These vectors are useful for checking a from-scratch implementation, but production code should use a library.

## Python examples

```python
import hashlib

vectors = [
    ("", "d41d8cd98f00b204e9800998ecf8427e"),
    ("a", "0cc175b9c0f1b6a831c399e269772661"),
    ("abc", "900150983cd24fb0d6963f7d28e17f72"),
]

for message, expected in vectors:
    actual = hashlib.md5(message.encode("utf-8"), usedforsecurity=False).hexdigest()
    print(repr(message), actual, actual == expected)
```

Objective: verify official vectors and make the non-security intent explicit. Dependencies: Python 3.11, standard library. The `usedforsecurity=False` argument is accepted in Python 3.9 and later and allows MD5 to be used in environments where it is otherwise blocked by FIPS policy. It does not make MD5 secure; it only declares that the result is used for a non-security purpose such as matching a legacy checksum.

Verified output:

```text
''  d41d8cd98f00b204e9800998ecf8427e True
'a' 0cc175b9c0f1b6a831c399e269772661 True
'abc' 900150983cd24fb0d6963f7d28e17f72 True
```

A common error on some Linux distributions is a `ValueError` stating that the algorithm is not allowed in FIPS mode. The fix is `usedforsecurity=False` for genuine non-security uses, or preferably switching to SHA-256.

## Collision attacks in detail

The first full MD5 collision by Wang, Feng, Lai, and Yu appeared in 2004. It produced two 128-byte messages with the same digest. The attack exploited differential paths through the compression function with carefully chosen message word differences.

Subsequent work by Klima in 2006 reduced the search to about one minute on a notebook PC. Stevens's 2007 work brought chosen-prefix collisions below ten seconds on contemporary hardware. Chosen-prefix collisions are far more dangerous because the attacker can specify the beginnings of both messages, making it possible to construct two meaningful documents with different content and a shared digest.

Applications followed quickly. In 2008, a research team created two X.509 certificates with different identities but the same MD5 hash, allowing a signature on one to validate the other. In 2009, short chosen-prefix collisions enabled a rogue CA certificate. The Flame malware used an MD5 collision to make a malicious binary appear to carry a Microsoft signature.

The practical collision security of MD5 is effectively zero. Collisions can be generated interactively on ordinary hardware.

## Preimage resistance

MD5's 128-bit output originally suggested $2^{128}$ preimage work. Structural attacks have reduced this. RFC 6151 cites a 2009 result by Sasaki and Aoki with complexity about $2^{123.4}$, which is faster than exhaustive search but still far from practical.

This matters for interpreting claims. Saying "MD5 is broken" usually refers to collision resistance. Its one-wayness remains mostly intact, but that is not a reason to keep using it, because most security protocols require collision resistance somewhere.

HMAC-MD5 is a related case. RFC 6151 notes that published attacks do not indicate a practical vulnerability when HMAC-MD5 is used as a MAC, though new protocol designs should use HMAC-SHA256. This illustrates that a broken hash can sometimes remain acceptable in a specific construction, but the margin is gone and migration is prudent.

## Current deprecation status

RFC 6151 states plainly that MD5 is no longer acceptable where collision resistance is required, such as digital signatures. It also says MD5 checksums are still acceptable when used solely to protect against accidental errors, and that applications must state clearly what security services they expect from MD5.

NIST's transition guidance, SP 800-131A, disallows MD5 for cryptographic use in federal systems. Major browsers and certificate authorities stopped accepting MD5-signed certificates years ago. Git moved away from MD5 long ago and is now migrating from SHA-1 as well.

The current recommendation is unambiguous: do not use MD5 for any new security design. Keep it only where a legacy protocol requires it and no security property is claimed.

## Comparison with other hashes

| Property | MD5 | SHA-1 | SHA-256 | SHA3-256 |
|---|---|---|---|---|
| Output | 128 bits | 160 bits | 256 bits | 256 bits |
| Block | 512 bits | 512 bits | 512 bits | 1088-bit rate |
| Construction | Merkle-Damgård | Merkle-Damgård | Merkle-Damgård | Sponge |
| Steps or rounds | 64 steps | 80 steps | 64 rounds | 24 rounds |
| Collision security | Broken | Broken | about 128 bits | about 128 bits |
| Status | Deprecated | Deprecated | Recommended | Recommended |

MD5 is faster than SHA-256 on many processors, but speed is not a reason to choose a broken algorithm. BLAKE2 and BLAKE3 provide better performance with intact security.

## Common mistakes

Using MD5 for password storage is doubly wrong: it is fast and it is broken. Use Argon2id.

Assuming an MD5 checksum proves authenticity. It only detects accidental changes unless an adversary is absent.

Using MD5 in a TLS ciphersuite or certificate signature. Modern TLS stacks reject these.

Assuming HMAC-MD5 is as strong as HMAC-SHA256. It is not, and RFC 6151 recommends against including it in new protocols.

Comparing MD5 digests without constant-time operations in a security context. Use `hmac.compare_digest`.

## Summary

MD5 is a 128-bit Merkle-Damgård hash from 1992 that was once ubiquitous. Its four-round, 64-step compression function was broken by differential cryptanalysis beginning in 2004, and chosen-prefix collisions by 2007 enabled practical signature forgery. RFC 6151 forbids its use where collision resistance is required, and NIST guidance disallows it for security use. It remains acceptable only as a non-security checksum. Use SHA-256, SHA-3, or BLAKE3 instead.

## The compression step in more detail

A high-level understanding of MD5 is enough for most readers, but a closer look makes the attack story clearer.

Each of the 64 steps selects one of four round functions $F$, $G$, $H$, or $I$, one of sixteen message words, one of 64 constants, and one of 64 rotation amounts. The message word order is not sequential; it follows a permutation that changes between rounds. This was intended to make differential attacks harder.

The round functions have different algebraic properties. The first and fourth are nonlinear in a way that depends on bit selections; the third is pure XOR. The XOR round is easier to analyse, which is one reason attackers focused on constructing paths through it.

All arithmetic is on 32-bit words with wraparound. The rotation amounts were chosen to produce good diffusion. A change in one input bit propagates into carries and rotations, spreading across the word within a few steps.

The compression function processes a 512-bit block and returns a 128-bit chaining value. Before the final block, the padding includes the original length as a 64-bit little-endian integer. If an implementation writes the length in big-endian order, all digests will be wrong even though the algorithm looks correct.

## Attack timeline

| Year | Result | Significance |
|---|---|---|
| 1993 | Pseudo-collisions for the compression function | First warning signs |
| 1996 | Compression-function collisions with chosen IV | Showed the core was weak |
| 2004 | Full MD5 collisions found | Collision resistance effectively gone |
| 2005 | Attack details published | Others could reproduce and improve |
| 2007 | Practical chosen-prefix collisions | Enabled meaningful document forgeries |
| 2008 | Rogue CA certificate demonstrated | Real-world PKI impact |
| 2009 | Short chosen-prefix collisions | Lowered the barrier further |
| 2010 | Flame malware used MD5 collisions | Confirmed exploitation in the wild |
| 2011 | RFC 6151 updated security considerations | Formal IETF deprecation for signatures |

The speed of improvement after 2004 is striking. Within four years, an academic curiosity became a tool for attacking certificate authorities. This pattern repeated more slowly with SHA-1.

## Legacy uses and what to do about them

MD5 persists in places where a digest was used as a non-security identifier. Some build systems use MD5 to detect unchanged files. Some database systems use it to shard keys. Some protocols include an MD5 checksum alongside a stronger hash for backward compatibility.

These uses are acceptable only if no adversary can influence the input in a way that matters. A build cache that uses MD5 to decide whether to reuse an object could be attacked if an adversary can supply source files; use SHA-256 instead. A sharding function does not need cryptographic collision resistance, so MD5 is harmless there, though a fast non-cryptographic hash would be simpler.

WhenMD5 appears in a legacy protocol, the migration depends on the role. If it is an integrity check with no adversary, it can stay. If it authenticates data in any way, replace it with HMAC-SHA256. If it signs documents, reissue the signatures with SHA-256 or SHA-3.

Do not simply wrap MD5 in another hash and call the result secure. Cascading two broken hashes can be weaker than expected, because multicollisions in the first make collisions in the second easier to find.

## Design summary for quick review

MD5 uses a 128-bit state, 512-bit blocks, and 64 steps grouped into four rounds. Its constants come from the sine function, and its rotation amounts are fixed by the standard. Padding appends a marker, zeros, and a 64-bit little-endian length. The digest is the four state words serialized in little-endian order.

The design was once considered strong because 128 bits implied $2^{64}$ collision work. Differential cryptanalysis showed that the round structure admitted high-probability collision paths. Those paths improved into chosen-prefix attacks and real certificate forgeries.

The lasting lesson is that speed and output length are not enough. A hash needs a compression function that resists structural attacks, and a design that remains safe when used in signatures and certificates.

## References

- [RFC 1321: The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321) — R. Rivest, IETF, April 1992. Accessed 2026-11-24.
- [RFC 6151: Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms](https://www.rfc-editor.org/rfc/rfc6151) — S. Turner and L. Chen, IETF, March 2011. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, August 2015. Accessed 2026-11-24.
- [How to Break MD5 and Other Hash Functions](https://www.iacr.org/archive/eurocrypt2005/34940019/34940019.pdf) — X. Wang and H. Yu, EUROCRYPT 2005. Accessed 2026-11-24.
- [NIST SP 800-131A: Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — National Institute of Standards and Technology, March 2019. Accessed 2026-11-24.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
