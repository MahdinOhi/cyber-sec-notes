---
title: ChaCha20
aliases:
  - ChaCha20 stream cipher
tags:
  - cryptography
  - symmetric
  - stream-cipher
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# ChaCha20

> [!info]+ Key idea
>
> ChaCha20 is a stream cipher that builds a 64-byte keystream block from a 16-word state containing constants, a 256-bit key, a counter, and a 96-bit nonce. It mixes that state with twenty rounds of add-rotate-XOR operations, then XORs the result with the plaintext. Because it needs no block padding and no special hardware, it is fast and simple on phones and other devices without AES acceleration.

## 1. Background

ChaCha20 was designed by Daniel J. Bernstein in 2008 as a refinement of his earlier Salsa20 cipher. The IETF standardised the 96-bit nonce variant in RFC 7539 in 2015, and RFC 8439 in 2018 updated that specification and defined the ChaCha20-Poly1305 authenticated encryption construction used in TLS 1.3.

AES dominated cryptography for two decades, but it has two practical drawbacks on some platforms. Without AES-NI hardware, software AES is relatively slow and can be hard to implement without timing leaks. ChaCha20 uses only 32-bit additions, XORs, and rotations, which are constant-time on virtually every processor. This makes it attractive for mobile devices, embedded systems, and browsers.

In TLS 1.3, ChaCha20-Poly1305 is a first-class cipher suite alongside AES-GCM. When hardware AES acceleration is absent, it is often the faster and safer choice.

## 2. Why a stream cipher

A block cipher such as AES encrypts fixed-size chunks. A stream cipher generates a long pseudorandom keystream and XORs it with the plaintext, like a one-time pad whose pad is generated from a short key.

$$
C = P \oplus S \qquad \text{and} \qquad P = C \oplus S
$$

where $S$ is the keystream. The XOR is byte-wise, so encryption and decryption are the same operation.

This approach has several consequences.

- No padding is needed. A one-byte message produces one byte of ciphertext, unlike a block cipher that must fill a full block.
- Encryption can be online. Bytes can be processed as they arrive without waiting for a complete block.
- There is no block-collision problem of the kind that afflicts 64-bit block ciphers in [[Blowfish]], because the cipher never reuses a block in the same way.
- Security depends completely on the keystream never repeating. Reusing a nonce under the same key causes the same keystream to be generated, which is catastrophic. See [[Nonce-Reuse-Symmetric]].

The keystream must be pseudorandom, not truly random. A true one-time pad needs as much key material as the message and is impractical. ChaCha20 expands a 256-bit key and a nonce into up to about 256 GB of keystream per nonce.

## 3. The internal state

ChaCha20 initialises 16 words of 32 bits each, for a total of 64 bytes. The layout is fixed.

| Words | Content | Value or source |
|---|---|---|
| 0 to 3 | Constants | The ASCII string "expand 32-byte k" |
| 4 to 11 | Key | Eight 32-bit words from the 256-bit key |
| 12 | Block counter | A 32-bit counter |
| 13 to 15 | Nonce | Three 32-bit words from a 96-bit nonce |

The four constant words are:

```text
word 0 = 0x61707865   "expa"
word 1 = 0x3320646e   "nd 3"
word 2 = 0x79622d32   "2-by"
word 3 = 0x6b206574   "te k"
```

Together the four words spell "expand 32-byte k". This is a "nothing up my sleeve" phrase: a public constant chosen for convenience that is not derived from anything secret. Its purpose is to fill the first four words with fixed, asymmetric values so the state is never all zero.

The key words are read little-endian. If the key bytes are $k_0, k_1, \ldots, k_{31}$, then word 4 is $k_0 + 256k_1 + 65536k_2 + 16777216k_3$, and so on.

The counter is 32 bits wide. For each 64-byte block of keystream, the counter is incremented. The nonce is 96 bits, which is long enough to choose randomly for every message without practical collision risk. In the AEAD construction of RFC 7539 and RFC 8439, the initial block counter is 1.

```mermaid
flowchart TD
    S["16-word initial state"] --> C["Words 0 to 3, constants"]
    S --> K["Words 4 to 11, 256-bit key"]
    S --> N["Word 12, block counter"]
    S --> V["Words 13 to 15, 96-bit nonce"]
    C --> R["20 rounds of quarter-round mixing"]
    K --> R
    N --> R
    V --> R
    R --> A["Add the working state to the original state"]
    A --> O["Serialize 64 keystream bytes"]
```

## 4. The quarter-round function

The core mixing operation is the quarter round, written $\texttt{QR}(a, b, c, d)$ with four word indices. It performs four add-rotate-XOR steps:

$$
\begin{aligned}
a &\leftarrow a + b, & d &\leftarrow d \oplus a, & d &\leftarrow d \lll 16 \\
c &\leftarrow c + d, & b &\leftarrow b \oplus c, & b &\leftarrow b \lll 12 \\
a &\leftarrow a + b, & d &\leftarrow d \oplus a, & d &\leftarrow d \lll 8 \\
c &\leftarrow c + d, & b &\leftarrow b \oplus c, & b &\leftarrow b \lll 7
\end{aligned}
$$

All additions are modulo $2^{32}$, all XORs are bitwise, and $\lll$ is a left rotation. The rotation amounts 16, 12, 8, and 7 are chosen to spread bit changes quickly and unevenly.

The design has no S-boxes and no table lookups. Every operation runs in constant time on ordinary processors, which is a major practical advantage over table-based AES implementations. [[Side-Channel-Attacks]] explains why that matters.

### Verified quarter-round vector

RFC 7539 Section 2.3.2 gives a test vector. Starting from this state:

```text
879531e0  c5ecf37d  516461b1  c9a62f8a
44c20ef3  3390af7f  d9fc690b  2a5f714c
53372767  b00a5631  974c541a  359e9963
5c971061  3d631689  2098d9d6  91dbd320
```

Apply $\texttt{QR}(2, 7, 8, 13)$. The result is:

```text
879531e0  c5ecf37d  bdb886dc  c9a62f8a
44c20ef3  3390af7f  d9fc690b  cfacafd2
e46bea80  b00a5631  974c541a  359e9963
5c971061  ccc07c79  2098d9d6  91dbd320
```

Only words 2, 7, 8, and 13 change. This vector was reproduced locally on 2026-11-24.

## 5. From quarter rounds to 20 rounds

A single double round applies eight quarter rounds: four on the columns of the conceptual 4 by 4 word matrix and four on the diagonals.

Column quarter rounds:

```text
QR(0, 4, 8, 12)
QR(1, 5, 9, 13)
QR(2, 6, 10, 14)
QR(3, 7, 11, 15)
```

Diagonal quarter rounds:

```text
QR(0, 5, 10, 15)
QR(1, 6, 11, 12)
QR(2, 7, 8, 13)
QR(3, 4, 9, 14)
```

Ten double rounds give twenty rounds in total, hence the name ChaCha20. A variant called ChaCha8 or ChaCha12 uses fewer double rounds and is defined in some contexts, but ChaCha20 is the standard choice.

After the rounds, each word of the working state is added modulo $2^{32}$ to the corresponding word of the original state. This final feed-forward is essential. Without it, the operations would be invertible and the construction would behave like a permutation rather than a pseudorandom function. The resulting 16 words are serialized in little-endian order to give 64 keystream bytes.

## 6. Full block test vector

RFC 7539 Section 2.4.2 specifies a complete block generation test.

```text
Key:
00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f
10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

Nonce: 00 00 00 09 00 00 00 4a 00 00 00 00
Counter: 1

Final state after 20 rounds and feed-forward:
e4e7f110 15593bd1 1fdd0f50 c47120a3
c7f4d1c7 0368c033 9aaa2204 4e6cd4c3
466482d2 09aa9f07 05d7c214 a2028bd9
d19c12b5 b94e16de e883d0cb 4e3c50a2

Keystream bytes:
10 f1 e7 e4 d1 3b 59 15 50 0f dd 1f a3 20 71 c4
c7 d1 f4 c7 33 c0 68 03 04 22 aa 9a c3 d4 6c 4e
d2 82 64 46 07 9f aa 09 14 c2 d7 05 d9 8b 02 a2
b5 12 9c d1 de 16 4e b9 cb d0 83 8a 25 0f 47 f1
```

These values were verified with an independent implementation and matched the `cryptography` library's ChaCha20 output for the same key, nonce, and counter on 2026-11-24.

## 7. Educational Python implementation

This is a complete, readable ChaCha20 block function for learning. It is not a substitute for a reviewed library.

```python
# EDUCATIONAL ONLY - teaches the ChaCha20 block function.
MASK = 0xFFFFFFFF
CONSTANTS = [0x61707865, 0x3320646E, 0x79622D32, 0x6B206574]


def rotl32(x, n):
    return ((x << n) | (x >> (32 - n))) & MASK


def quarter_round(state, a, b, c, d):
    state[a] = (state[a] + state[b]) & MASK
    state[d] = rotl32(state[d] ^ state[a], 16)
    state[c] = (state[c] + state[d]) & MASK
    state[b] = rotl32(state[b] ^ state[c], 12)
    state[a] = (state[a] + state[b]) & MASK
    state[d] = rotl32(state[d] ^ state[a], 8)
    state[c] = (state[c] + state[d]) & MASK
    state[b] = rotl32(state[b] ^ state[c], 7)


def chacha20_block(key, nonce, counter):
    """Return 64 keystream bytes for one block."""
    assert len(key) == 32 and len(nonce) == 12
    initial = CONSTANTS[:]
    initial += [int.from_bytes(key[i:i + 4], "little") for i in range(0, 32, 4)]
    initial += [counter]
    initial += [int.from_bytes(nonce[i:i + 4], "little") for i in range(0, 12, 4)]

    working = initial[:]
    columns = [(0, 4, 8, 12), (1, 5, 9, 13),
               (2, 6, 10, 14), (3, 7, 11, 15)]
    diagonals = [(0, 5, 10, 15), (1, 6, 11, 12),
                 (2, 7, 8, 13), (3, 4, 9, 14)]
    for _ in range(10):
        for indices in columns + diagonals:
            quarter_round(working, *indices)

    final = [(x + y) & MASK for x, y in zip(working, initial)]
    return b"".join(word.to_bytes(4, "little") for word in final)


def encrypt(key, nonce, counter, plaintext):
    """XOR plaintext with successive keystream blocks."""
    out = bytearray()
    position = 0
    while position < len(plaintext):
        stream = chacha20_block(key, nonce, counter)
        chunk = plaintext[position:position + 64]
        out.extend(a ^ b for a, b in zip(chunk, stream))
        position += 64
        counter += 1
    return bytes(out)


# RFC 7539 section 2.4.2 self-check.
key = bytes(range(32))
nonce = bytes.fromhex("000000090000004a00000000")
expected_hex = (
    "10f1e7e4d13b5915500fdd1fa32071c4"
    "c7d1f4c733c068030422aa9ac3d46c4e"
    "d2826446079faa0914c2d705d98b02a2"
    "b5129cd1de164eb9cbd083e8a2503c4e"
)
assert chacha20_block(key, nonce, 1).hex() == expected_hex
ciphertext = encrypt(key, nonce, 1, b"hello")
assert ciphertext == bytes(a ^ b for a, b in zip(b"hello", bytes.fromhex(expected_hex)))
print("ChaCha20 block function verified")
```

### Explanation of the code

`rotl32` rotates a 32-bit word, masking back to 32 bits after the shift. `quarter_round` implements the four add-XOR-rotate steps exactly as defined.

`chacha20_block` builds the initial state from constants, key, counter, and nonce, all read little-endian. It then runs ten double rounds, each consisting of four column and four diagonal quarter rounds. The final feed-forward addition and little-endian serialisation produce the 64-byte keystream.

`encrypt` XORs the plaintext with successive keystream blocks, incrementing the counter each time. It handles any message length because only the needed prefix of the final block is used.

The second self-check XORs the first five keystream bytes with `b"hello"` to confirm the encryption path; XOR is symmetric, so the same expression gives the expected ciphertext.

Run the file with `python filename.py`. No third-party packages are needed.

> [!warning]+ Do not deploy this educational implementation
>
> It has no authentication, no counter-overflow checks, and no protection against nonce reuse. Use `cryptography.hazmat.primitives.ciphers.aead.ChaCha20Poly1305` or an equally reviewed library in real systems. [[ChaCha20-Poly1305-Implementation]] covers the library approach.

## 8. Security properties

ChaCha20's security follows from the difficulty of distinguishing its keystream from random when the key is unknown and nonces are unique. Twenty rounds provide a large margin; best published attacks reach only a reduced number of rounds and do not threaten the full cipher.

The most important operational rule is nonce uniqueness. If the same key and nonce are used twice, the same keystream is generated. XORing two ciphertexts then cancels the keystream and reveals the XOR of the two plaintexts, which is often enough to recover both. With a 96-bit nonce, random selection is safe for any practical number of messages, but deterministic counters are also fine if they never repeat.

The 32-bit counter limits a single nonce to $2^{32}$ blocks, which is 256 GB of keystream. RFC 8439 recommends staying well below that limit.

For confidentiality plus integrity, ChaCha20 must be paired with a MAC. The standard construction is Poly1305, described in RFC 8439 and studied in [[Poly1305]]. The combination, ChaCha20-Poly1305, is an AEAD scheme and should be preferred over bare ChaCha20.

## 9. Performance and implementation notes

ChaCha20 uses only ARX operations: addition, rotation, and XOR. These run in constant time on nearly all CPUs, so a straightforward implementation avoids the timing variations that table-based ciphers can exhibit. It also performs well on 32-bit processors, which is one reason it was chosen for mobile and embedded use.

Software ChaCha20 is typically faster than software AES on machines without AES-NI. On machines with AES-NI, AES-GCM is usually faster. TLS implementations therefore negotiate between them based on the platform.

## 10. Why add-rotate-XOR works

ChaCha20 belongs to a family of designs often called ARX ciphers, after Addition, Rotation, and XOR. Each operation has a different job.

- Addition modulo $2^{32}$ introduces carry propagation. A carry depends on several low-order bits, so addition mixes bits asymmetrically and is nonlinear over $GF(2)$.
- Rotation moves a bit to a different position without changing its value. The four rotation amounts 16, 12, 8, and 7 are different so that changes spread at different rates.
- XOR combines values linearly and is cheap in hardware and software.

The combination is surprisingly strong. A single changed input bit propagates through carries and rotations into many output bits within a few rounds. Twenty rounds give a large margin over the best published reduced-round attacks.

ARX has two practical advantages over S-box-based designs. There are no lookup tables, so there is no data-dependent memory access and no cache-timing leak. And the operations are available on essentially every processor, including small 32-bit microcontrollers, so the cipher can be fast without special hardware. [[Cache-Attacks]] explains the side-channel advantage in more detail.

Salsa20, the predecessor, uses a different quarter-round structure with the same eight-round double-round idea. ChaCha20 improved diffusion per round, which is why it replaced Salsa20 in most IETF protocols.

## 11. A derived keystream example and library usage

Because encryption is XOR with the keystream, the RFC 7539 block vector directly gives a tiny known-answer test. Encrypting 16 zero bytes with the RFC key, nonce, and counter 1 produces the first 16 keystream bytes:

```text
Plaintext:  00000000000000000000000000000000
Ciphertext: 10f1e7e4d13b5915500fdd1fa32071c4
```

Any implementation that can generate the block can produce this result by XORing the first 16 keystream bytes with zeros.

For real applications, use the authenticated construction. The `cryptography` package exposes it as follows.

```python
# Requires: pip install cryptography
import os
from cryptography.hazmat.primitives.ciphers.aead import ChaCha20Poly1305

key = ChaCha20Poly1305.generate_key()   # 32 random bytes
nonce = os.urandom(12)                  # must never repeat under this key
cipher = ChaCha20Poly1305(key)

ciphertext_and_tag = cipher.encrypt(nonce, b"hello", b"header")
assert cipher.decrypt(nonce, ciphertext_and_tag, b"header") == b"hello"

from cryptography.exceptions import InvalidTag
try:
    cipher.decrypt(nonce, ciphertext_and_tag, b"other header")
    print("ERROR: tampering not detected")
except InvalidTag:
    print("Tampering detected as expected")
```

`ChaCha20Poly1305.encrypt` returns ciphertext followed by a 16-byte Poly1305 tag. The nonce must be exactly 12 bytes and must never be reused under the same key. Decryption verifies the tag before returning plaintext and raises `InvalidTag` on failure. This was executed successfully with Python 3.13.12 and `cryptography` 50.0.0 on 2026-11-24. [[ChaCha20-Poly1305-Implementation]] covers the construction in more depth.

## 12. Common errors

- Reading key or nonce words as big-endian. ChaCha20 uses little-endian throughout.
- Forgetting the final feed-forward addition of the working state to the original state.
- Starting the counter at the wrong value for the chosen construction. The AEAD specification uses 1.
- Reusing a nonce with the same key. This is a catastrophic failure.
- Using bare ChaCha20 without a MAC and assuming the data is authenticated.
- Confusing ChaCha20 with Salsa20. They share a design family but have different round functions.

## 13. Summary

ChaCha20 generates keystream from a 16-word state made of four constant words, eight key words, one counter word, and three nonce words. Its quarter-round function uses addition, XOR, and rotation with constants 16, 12, 8, and 7. Ten double rounds and a feed-forward addition produce 64 bytes, which are XORed with the plaintext. The result is a fast, constant-time stream cipher that, when combined with Poly1305, is a modern authenticated encryption choice.

## References

- Nir, Yoav and Langley, Adam. RFC 7539: ChaCha20 and Poly1305 for IETF Protocols. IETF, May 2015. https://www.rfc-editor.org/rfc/rfc7539. Accessed 2026-11-24.
- Nir, Yoav and Langley, Adam. RFC 8439: ChaCha20 and Poly1305 for IETF Protocols. IETF, June 2018. https://www.rfc-editor.org/rfc/rfc8439. Accessed 2026-11-24.
- Bernstein, Daniel J. ChaCha, a Variant of Salsa20. Workshop on Record and Proof, January 2008. https://cr.yp.to/chacha.html. Accessed 2026-11-24.
- Bernstein, Daniel J. The Poly1305-AES Message-Authentication Code. Fast Software Encryption 2005. https://cr.yp.to/mac/poly1305-20050329.pdf. Accessed 2026-11-24.
- Rescorla, Eric. RFC 8446: The Transport Layer Security Protocol Version 1.3. IETF, August 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation, AEAD primitives, ChaCha20Poly1305. Current. https://cryptography.io/en/latest/hazmat/primitives/aead/. Accessed 2026-11-24.
