---
title: Stream Ciphers
aliases:
  - Stream Cipher
tags:
  - cryptography
  - symmetric
  - foundations
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Stream Ciphers

> [!info]+ Key idea
>
> A stream cipher encrypts data one bit or byte at a time by generating a long pseudorandom keystream from a short key and combining it with the plaintext using XOR. It is fast, has no padding requirement, and underlies modern algorithms such as ChaCha20, but it fails catastrophically if the same keystream is ever reused.

## What this note covers

This note explains how stream ciphers work, how a keystream is generated and combined with plaintext, the difference between synchronous and self-synchronising designs, and the critical rule that a keystream must never be reused. It presents a small Python demonstration of the XOR mechanism, explains keystream generators and their security requirements, and surveys historical and modern stream ciphers.

The note builds on [[Secret-Key-Encryption]] and contrasts with [[Block-Ciphers]]. It leads into [[ChaCha20]], and its security caveats connect to [[Nonces]], [[Nonce-Reuse-Symmetric]], [[Counter-Management]], and [[Information-Theoretic-Security]].

## Definition and basic idea

A stream cipher encrypts a message as a sequence of small units, typically bits or bytes, rather than in large fixed blocks. It does this by producing a long sequence of pseudorandom bits called the keystream (a stream of bits that looks random to anyone who does not know the key) and combining that keystream with the plaintext.

For a stream cipher, encryption at position $i$ is:

\[
C_i = P_i \oplus Z_i
\]

where $P_i$ is the plaintext bit at position $i$, $Z_i$ is the keystream bit at position $i$, $C_i$ is the ciphertext bit, and $\oplus$ is bitwise exclusive-OR (XOR). Decryption is identical because XOR is its own inverse:

\[
P_i = C_i \oplus Z_i
\]

This means encryption and decryption use the same operation. The diagram below shows the flow.

```mermaid
flowchart LR
    K["Secret key K"] --> G["Keystream generator"]
    N["Nonce or IV"] --> G
    G -->|"keystream Z"| X["XOR combiner"]
    P["Plaintext bits P"] --> X
    X -->|"ciphertext bits C"| CH["Channel"]
    CH --> X2["XOR combiner"]
    G -.->|"same keystream regenerated"| X2
    X2 --> P2["Recovered plaintext P"]
```

The dotted line shows the essential requirement: the receiver must regenerate exactly the same keystream. Both sides share the key and a public value called a nonce or initialization vector (see [[Nonces]] and [[Initialization-Vectors]]), which lets them start the keystream at the same point.

## Why XOR

XOR is chosen because of a simple and useful property. For any bit $b$:

\[
b \oplus b = 0, \quad b \oplus 0 = b
\]

Therefore $(P_i \oplus Z_i) \oplus Z_i = P_i \oplus (Z_i \oplus Z_i) = P_i \oplus 0 = P_i$. The keystream cancels itself out on decryption.

XOR also has the property that if the keystream bits are truly random and uniformly distributed (each bit equally likely to be 0 or 1, and independent of every other bit), then the ciphertext is completely random and reveals nothing about the plaintext. This is the idea behind the one-time pad, covered in [[One-Time-Pad]]. A practical stream cipher replaces truly random keystream bits with pseudorandom ones generated from a short key, trading perfect security for practicality.

> [!warning]+ The keystream must never be reused
>
> If the same keystream $Z$ is used to encrypt two different plaintexts $P$ and $P'$, then an attacker who obtains both ciphertexts can XOR them together: $C \oplus C' = (P \oplus Z) \oplus (P' \oplus Z) = P \oplus P'$. The keystream cancels out, leaving the XOR of the two plaintexts, which leaks both messages. This is the two-time pad failure, explained in [[One-Time-Pad]] and [[Nonce-Reuse-Symmetric]].

## The keystream generator

The security of a stream cipher rests entirely on the keystream generator (often called a pseudorandom generator, or PRG; see [[Secure-Random-Number-Generation]] for the related topic of true randomness). The generator takes a short secret key and a public nonce and stretches them into a long keystream:

\[
Z = G(K, N)
\]

where $G$ is the generator, $K$ is the secret key, $N$ is the nonce, and $Z$ is the keystream. A good generator must satisfy three requirements:

- The keystream must look random. No efficient attacker should be able to distinguish $Z$ from a truly random string of the same length. This is the pseudorandomness requirement, formalised in [[Computational-Security]].
- The keystream must be unpredictable. Knowing part of the keystream must not let an attacker predict the rest. If an attacker learns the generator's internal state, the whole stream is compromised.
- Different nonces must give unrelated keystreams. Reusing a key with a fresh nonce must produce a completely different stream, so the nonce is there to prevent keystream reuse.

Most practical generators are built around a state that is updated repeatedly. At each step, a small part of the state is output as keystream, and then the state is updated using a non-linear function. Modern designs such as ChaCha20 use a addition-rotation-XOR (ARX) construction: repeated addition, rotation, and XOR operations on 32-bit words, which are fast in software and hard to analyse.

## Synchronous versus self-synchronising stream ciphers

Stream ciphers come in two varieties based on how the keystream depends on previous ciphertext.

A synchronous stream cipher generates the keystream independently of the plaintext and ciphertext. It depends only on the key and nonce, and both sender and receiver must stay perfectly in step. If a bit is lost or inserted during transmission, the keystream at the receiver becomes misaligned and all following plaintext is garbled until synchronisation is restored.Advantages: errors do not spread (a corrupted ciphertext bit affects only the corresponding plaintext bit), and the cipher can be analysed cleanly. ChaCha20 is synchronous.

A self-synchronising (or asynchronous) stream cipher makes the keystream depend on a fixed number of previous ciphertext bits. If bits are lost, the receiver eventually resynchronises automatically after the corrupted window passes. A drawback is that a single ciphertext error affects several plaintext bits. Historical examples existed, but this design is rare in modern systems.

A third category, sometimes called a stateful or feedback cipher, uses the plaintext or ciphertext in its state update. These need careful analysis to avoid weaknesses.

## Educational Python example: the XOR mechanism

The following Python program demonstrates the XOR combination of a keystream with a plaintext. It uses `hashlib` to derive a deterministic keystream from a key and nonce purely for illustration. This construction is NOT a secure stream cipher and must never be used for real encryption, because a hash-based counter keystream is not a vetted pseudorandom generator and the example provides no authentication.

```python
"""Educational demonstration of stream-cipher XOR. NOT secure, do not reuse."""
import hashlib

def keystream(key: bytes, nonce: bytes, length: int) -> bytes:
    """Derive a deterministic byte stream for teaching only."""
    out = bytearray()
    counter = 0
    while len(out) < length:
        block = hashlib.sha256(nonce + counter.to_bytes(4, "big") + key).digest()
        out.extend(block)
        counter += 1
    return bytes(out[:length])

def xor_bytes(data: bytes, stream: bytes) -> bytes:
    """Combine data with a keystream using XOR."""
    return bytes(a ^ b for a, b in zip(data, stream))

def encrypt(plaintext: bytes, key: bytes, nonce: bytes) -> bytes:
    return xor_bytes(plaintext, keystream(key, nonce, len(plaintext)))

def decrypt(ciphertext: bytes, key: bytes, nonce: bytes) -> bytes:
    return xor_bytes(ciphertext, keystream(key, nonce, len(ciphertext)))

key = b"teaching-key"
nonce = b"nonce-1"
message = b"Attack at dawn"

ciphertext = encrypt(message, key, nonce)
print("Ciphertext (hex):", ciphertext.hex())
print("Decrypted       :", decrypt(ciphertext, key, nonce).decode())

# Demonstrate nonce reuse: the two ciphertexts cancel the keystream
m2 = b"Retreat at dawn"
c2 = encrypt(m2, key, nonce)               # same key and nonce reused
leak = xor_bytes(ciphertext, c2)           # equals message XOR m2
expected = xor_bytes(message, m2)
print("Reuse leak equals plaintext XOR:", leak == expected)
```

To run it, save as `stream_xor_demo.py` and run `python stream_xor_demo.py` with Python 3.11 or later; no extra packages are needed. The first two lines show the ciphertext in hexadecimal and the recovered plaintext. The last line prints `True`, proving that reusing the nonce cancels the keystream and exposes the XOR of the two messages. This illustrates why every encryption with the same key must use a fresh nonce (see [[Nonce-Reuse-Symmetric]]).

The code was reasoned through carefully but was not executed in the writing environment, so treat the printed hex string as illustrative rather than verified output. For real encryption, use an authenticated construction such as AES-GCM ([[GCM]]) or ChaCha20-Poly1305 ([[ChaCha20]]) from the `cryptography` library.

## Historical and modern stream ciphers

- The one-time pad is the only perfectly secure stream cipher, using a truly random keystream as long as the message; see [[One-Time-Pad]]. It is impractical for most uses because of the key length.
- RC4 was a widely used stream cipher designed by Ron Rivest. It is simple and fast but has well-known biases in its keystream that allow attackers to recover information, especially in the early bytes. It is now deprecated and must not be used; TLS 1.3 prohibits it. Consult the references for the analysis of its biases.
- A5/1 is a stream cipher used in 2G mobile communications. It has a small state and is broken by known-plaintext attacks.
- ChaCha20, designed by Daniel Bernstein, is the modern recommended software stream cipher. It is fast, constant-time, and paired with the Poly1305 authenticator in RFC 8439 ([[ChaCha20]]). It is used in TLS 1.3, WireGuard, and OpenSSH.
- Salsa20 is the predecessor of ChaCha20; ChaCha improves its diffusion.

The important pattern is that stream ciphers are attractive for software performance but notoriously easy to get wrong, especially around nonce handling. Modern guidance prefers a small number of well-analysed designs (ChaCha20, or AES in CTR mode which behaves like a stream cipher) rather than custom constructions.

## Advantages and limitations

Stream ciphers offer several advantages:

- They need no padding, because they operate on data of any length, one unit at a time. Contrast with block ciphers and [[Padding-Schemes]].
- They are often very fast in software, especially ARX-based designs.
- Encryption and decryption are the same XOR operation, simplifying implementation.
- They can process streaming data with low and constant memory, useful for network links.

But they carry serious limitations:

- Keystream reuse is catastrophic. Correct nonce management ([[Nonces]], [[Counter-Management]]) is mandatory.
- Bare stream ciphers provide no integrity. An attacker who flips a ciphertext bit flips the corresponding plaintext bit, a malleability that is exploited in real attacks. An authenticator such as Poly1305 or GCM is required; see [[Authenticated-Encryption]].
- Synchronous designs desynchronise if data is lost in transit.
- A flaw in the keystream generator may be subtle and hard to detect; RC4's biases took years to be fully appreciated.

## Historical failures and lessons

The history of stream ciphers is full of instructive failures.

RC4 was designed by Ron Rivest in 1987 and became extremely popular because it was fast and simple. Over time, researchers discovered statistical biases in its keystream, particularly in the first bytes of output. These biases allowed attackers to recover plaintext in protocols that used RC4 with related keys, most notably in Wi-Fi's WEP protocol and in parts of TLS. RC4 is now prohibited by TLS 1.3 and must not be used.

A5/1, a stream cipher used in 2G mobile phone networks, has a small 64-bit state and was broken by known-plaintext attacks within a few years of its design being reverse-engineered. The lesson is that a small internal state limits the generator's complexity and allows time-memory trade-off attacks.

Grain, Trivium, and MICKEY are modern lightweight stream ciphers designed for constrained hardware, evaluated in the eSTREAM project. They illustrate that designing a secure stream cipher is harder than it looks and that only well-analysed designs should be used.

The general lesson: stream ciphers are easy to specify but hard to get right. Biases that take years to discover can be fatal, and nonce misuse can break an otherwise perfect design instantly. Use a standard, well-analysed algorithm such as ChaCha20.

## Stream ciphers versus block ciphers in CTR mode

CTR mode ([[CTR]]) makes a block cipher behave like a stream cipher: it encrypts counter blocks to generate a keystream, then XORs with the plaintext. The practical difference is in the underlying primitive. A dedicated stream cipher such as ChaCha20 is designed from scratch for software speed and constant-time behaviour. A block cipher used in CTR mode inherits the block cipher's design and hardware support; AES-CTR is extremely fast on machines with AES-NI.

Both approaches require the same discipline: a unique nonce per key, no keystream reuse, and an authentication tag. Neither provides integrity on its own. The choice between them is usually about platform: AES-CTR where AES acceleration exists, ChaCha20 elsewhere, ideally wrapped in an AEAD mode ([[GCM]], [[ChaCha20]]).

## Common mistakes

Reusing a nonce with the same key, which cancels the keystream; see [[Nonce-Reuse-Symmetric]].

Using `random` instead of `secrets` for nonce generation in Python.

Assuming that a stream cipher provides integrity; it does not.

Implementing a custom keystream generator from a hash function, as in the educational example. Real generators require extensive analysis.

Using RC4 or other deprecated designs for compatibility.

## Judging keystream quality

Engineers test candidate keystream generators with statistical batteries before trusting them. The NIST Statistical Test Suite (SP 800-22) includes tests such as frequency (are 0s and 1s equally common?), runs (are transitions between values frequent enough?), and autocorrelation (is the stream correlated with a shifted copy of itself?). A generator whose output fails any of these is clearly flawed.

Passing statistical tests is necessary but not sufficient. A generator can look perfectly random in every statistical test and still be predictable if its internal state is small or its update function is algebraically weak. RC4 passed many casual tests for years before its biases were understood. Security therefore also requires structural analysis: the state must be large enough to resist time-memory trade-offs, and the update function must resist algebraic and correlation attacks. This is why stream ciphers are designed and analysed by specialists and why the field converged on a few well-studied constructions such as ChaCha20.

## Summary

A stream cipher generates a pseudorandom keystream from a key and nonce and XORs it with the plaintext bit by bit. Encryption and decryption are the same operation, and no padding is needed. Security depends entirely on the keystream being unpredictable and never reused: reusing a nonce cancels the keystream and reveals the XOR of the two plaintexts. Synchronous stream ciphers generate the keystream independently of the data and are the modern norm; ChaCha20 is the recommended example. A stream cipher by itself does not authenticate data, so it must be paired with a MAC. Do not use RC4 or home-made hash-based keystreams; use a vetted authenticated construction such as ChaCha20-Poly1305 or AES-GCM.

## References

- [RFC 8439: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc8439) — IETF, 2018. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-24.
- [NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [ChaCha20 and Poly1305](https://cr.yp.to/chacha.html) — Daniel J. Bernstein, 2008. Accessed 2026-11-24.
- [Introduction to Modern Cryptography](https://www.cryptoplexity.org/) — Jonathan Katz and Yehuda Lindell, CRC Press, 3rd edition, 2020. Accessed 2026-11-24.
- [Handbook of Applied Cryptography](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
