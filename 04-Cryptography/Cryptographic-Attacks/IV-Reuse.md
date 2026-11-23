---
title: IV Reuse
aliases:
  - Initialization Vector Reuse
  - Repeated IV Attack
tags:
  - cryptography
  - cryptanalysis
  - block-ciphers
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# IV Reuse

> [!info]+ Key idea
>
> Reusing an initialization vector with the same key in modes such as CBC leaks whether two plaintexts share a common prefix and, when combined with known plaintext, exposes more structure. A predictable or repeated IV defeats the randomization that the mode depends on.

---

## Definition and Scope

An initialization vector (IV) is an input that randomizes encryption so that encrypting the same plaintext twice gives different ciphertexts. If the IV is reused or predictable, that randomization is lost and information leaks.

IV reuse is an implementation and protocol failure, not an algorithm weakness. It is closely related to [[Nonce-Reuse-Attacks]]; the distinction is mostly one of terminology, with IV often used for the random starting block in CBC and nonce for the counter value in stream-like modes. See [[Initialization-Vectors]] and [[CBC]].

> [!warning]+ Classification
>
> IV reuse is a usage failure. AES-CBC is secure when the IV is unpredictable and unique per message. The examples here use local toy data only.

---

## Historical Background

The need for a random IV in CBC was understood early, and standards such as NIST SP 800-38A require it. Despite this, IV reuse and predictable IVs have appeared in real systems. A notable case was the BEAST attack against TLS 1.0 in 2011: TLS 1.0 allowed the IV for a record to be the last ciphertext block of the previous record, making it predictable to an attacker who could influence plaintext. Combined with a chosen-plaintext capability, this enabled plaintext recovery. See [[BEAST]].

The broader lesson — that unauthenticated encryption with predictable inputs is fragile — helped drive the move to AEAD and to TLS 1.2 and 1.3 designs that avoid the problem. See [[TLS-1.3]].

---

## Target Algorithms and Protocols

IV reuse affects:

- CBC mode, where reusing an IV lets an attacker detect equal plaintext prefixes and, with known plaintext, learn more. See [[CBC]].
- CFB and OFB modes, which also depend on unique IVs. See [[CFB]] and [[OFB]].
- Any mode where the IV initializes a random-looking but deterministic process.

It does not affect AEAD modes in the same way when nonces are unique, though nonce reuse in GCM is far more damaging. See [[Nonce-Reuse-Attacks]].

---

## Required Conditions and Attacker Capabilities

- Two or more messages encrypted under the same key with the same IV.
- Access to the ciphertexts.
- Ideally some known plaintext or control over part of the plaintext, as in the [[Chosen-Plaintext-Attacks-Crypto]] model.

---

## Mathematical and Technical Foundation

In CBC encryption the first ciphertext block is:

\[ C_1 = E_K(P_1 \oplus IV) \]

If the same IV is used for two messages, then equal first plaintext blocks produce equal first ciphertext blocks:

\[ P_1 = P_1' \implies C_1 = C_1' \]

This reveals whether two messages share a prefix, which is an information leak. More powerfully, if an attacker knows $P_1$ and observes $C_1$, then for another message with the same IV:

\[ P_1' = D_K(C_1') \oplus IV \]

and the XOR relation between the two plaintexts becomes tied to the ciphertexts in a way that can be exploited with chosen plaintext. In particular, if the attacker can choose $P_1'$, they can test guesses about $D_K$ of a block.

For a predictable IV, such as using the previous ciphertext block as the next IV, an attacker who knows the plaintext of one record knows the IV of the next, enabling chosen-boundary attacks like BEAST.

The fundamental requirement is that the IV be unpredictable and unique for each message under a given key. For CBC, NIST requires the IV to be a random or otherwise unpredictable value transmitted with the ciphertext.

---

## Attack Mechanism

- Collect ciphertexts encrypted under the same key and detect repeated IVs.
- Compare first blocks to identify messages with equal plaintext prefixes.
- With known plaintext, derive relationships that expose further plaintext or enable chosen-plaintext tests.
- In predictable-IV settings, force plaintext boundaries that make the next IV known and exploit the resulting structure.

---

## Step-by-Step Conceptual Demonstration

Objective: show that repeated IVs in CBC make equal plaintext prefixes visible, offline.

Dependencies: Python 3.11 standard library.

The example uses a toy block encryption to show that the same IV and same plaintext produce the same first ciphertext block, while a fresh IV hides the equality.

```python
def toy_block_encrypt(block, key):
    # Educational toy: reversible byte shift, not real encryption.
    return bytes((b ^ key) for b in block)

def cbc_first_block(p1, iv, key):
    x = bytes(a ^ b for a, b in zip(p1, iv))
    return toy_block_encrypt(x, key)

key = 0x2F
iv_fixed = bytes([0x01, 0x02, 0x03, 0x04])
p1 = bytes([0x10, 0x20, 0x30, 0x40])
p2 = bytes([0x10, 0x20, 0x30, 0x40])

c1 = cbc_first_block(p1, iv_fixed, key)
c2 = cbc_first_block(p2, iv_fixed, key)
iv_fresh = bytes([0xA1, 0xB2, 0xC3, 0xD4])
c3 = cbc_first_block(p2, iv_fresh, key)
print("reused IV leaks equality:", c1 == c2)
print("fresh IV hides equality:", c1 != c3)
```

`cbc_first_block` models the first CBC block, and the comparison shows the leak. Expected output: True and True. This is illustrative and not recorded from a verified run.

Common errors include thinking the IV must be secret — it need not be, only unpredictable and unique — and confusing IV reuse with nonce reuse in GCM, which is far more severe. Production limits: never use CBC without a MAC; prefer AEAD. A safe environment is an offline venv.

---

## Security Impact

IV reuse leaks plaintext equality and structure and can enable chosen-plaintext attacks that recover data. In historical TLS CBC attacks it allowed decryption of sensitive records. The impact is confidentiality loss, and because CBC without a MAC is malleable, integrity may also be at risk. See [[Chosen-Ciphertext-Vulnerabilities]].

---

## Detection

Detect IV reuse by logging IVs per key and alerting on duplicates or patterns. Check that IVs are generated from a cryptographic source and transmitted with ciphertext. Protocol analysis should confirm that IVs are unpredictable before encryption, not derived from previous ciphertexts in a predictable way.

---

## Prevention and Mitigation

- Generate a fresh, unpredictable IV for every message using a cryptographic random source. See [[Secure-Random-Number-Generation]].
- Never derive the next IV from the previous ciphertext in a way the attacker can predict.
- Prefer AEAD modes such as GCM or ChaCha20-Poly1305, and follow their nonce rules. See [[AEAD]].
- If CBC is unavoidable, use encrypt-then-MAC and unique random IVs. See [[Authenticated-Encryption]].
- Use TLS 1.3, which removed CBC and predictable-IV designs. See [[TLS-1.3]].

---

## Current Relevance

IV reuse is a practical failure in legacy CBC systems and custom protocols. It is not relevant to correctly configured AEAD, where the analogous nonce rules are stricter but well understood. Migrating to AEAD is the durable fix.

> [!important]+ Practicality statement
>
> Practical against CBC with repeated or predictable IVs, especially with known plaintext. Not a threat to AEAD with unique nonces. The defence is fresh unpredictable IVs, or better, using AEAD.

---

## Related Concepts

A close relative of [[Nonce-Reuse-Attacks]], rooted in [[Weak-Random-Number-Generation]]. Applies to [[CBC]], [[CFB]], and [[OFB]]. Historically exploited in [[BEAST]]. Defended by [[Initialization-Vectors]] and [[AEAD]].

---

## References

- National Institute of Standards and Technology. *NIST SP 800-38A: Recommendation for Block Cipher Modes of Operation*. 2001. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf — Accessed 2026-11-24.
- Duong, T. and Rizzo, J. "Here come the ⊕ Ninjas." Unpublished research note on BEAST, 2011. Accessed 2026-11-24.
- AlFardan, N. J. and Paterson, K. G. "Lucky Thirteen: Breaking the TLS and DTLS Record Protocols." *IEEE Symposium on Security and Privacy*, 2013. Accessed 2026-11-24.
- Rescorla, E. *The Transport Layer Security (TLS) Protocol Version 1.3*, RFC 8446. IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446 — Accessed 2026-11-24.
- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapter 7. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- Rogaway, P. "Nonce-Based Symmetric Encryption." *Fast Software Encryption (FSE 2004)*, LNCS 3017, Springer, 2004. Accessed 2026-11-24.
