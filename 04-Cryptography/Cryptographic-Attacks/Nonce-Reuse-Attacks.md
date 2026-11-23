---
title: Nonce Reuse Attacks
aliases:
  - Nonce Reuse
  - Repeated Nonce Attack
tags:
  - cryptography
  - cryptanalysis
  - AEAD
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Nonce Reuse Attacks

> [!info]+ Key idea
>
> Reusing a nonce with the same key in a modern AEAD cipher is catastrophic. In AES-GCM it leaks the XOR of the two plaintexts and can reveal the authentication key, allowing an attacker to forge messages. In stream ciphers it exposes the keystream directly.

---

## Definition and Scope

A nonce (number used once) is a value that must be unique per encryption under a given key. If the same nonce is used twice with the same key, the security guarantees of most modes collapse. This is an implementation and protocol failure, not a weakness in the underlying cipher.

Nonce reuse affects stream ciphers, counter mode, GCM, ChaCha20-Poly1305, and signature schemes. It is one of the most dangerous and easiest-to-make mistakes in modern cryptography. See [[Nonces]] and [[AEAD]].

> [!warning]+ Classification
>
> Nonce reuse is an implementation failure. AES-GCM and ChaCha20-Poly1305 remain secure when nonces are unique. The attack exploits violated usage conditions, not a broken algorithm. All examples here use local toy data only.

---

## Historical Background

The danger of nonce reuse has been understood since the earliest stream ciphers, where reusing a keystream exposes the XOR of messages. It gained new prominence with the widespread adoption of AES-GCM. In 2016 Adrian et al. showed that nonce reuse in GCM could be exploited operationally, and the practice of randomly generating 96-bit GCM nonces was shown to be risky because of birthday collisions after about $2^{32}$ messages.

In signatures, reusing the ECDSA nonce famously led to the PS3 private key recovery in 2010, and the "Mining your Ps and Qs" style analysis of weak randomness showed that repeated or predictable nonces can reveal keys. The cryptographic community now treats nonce uniqueness as a hard requirement and has developed misuse-resistant schemes where possible. See [[Weak-Random-Number-Generation]] and [[ECDSA]].

---

## Target Algorithms and Protocols

Nonce reuse affects:

- AES-GCM, where reuse leaks plaintext XOR and can compromise the GHASH authentication key. See [[GCM]].
- ChaCha20-Poly1305, where reuse leaks keystream and enables forgery. See [[ChaCha20]].
- CTR and other counter-based stream modes. See [[CTR]].
- ECDSA and DSA signatures, where reused nonces reveal the private key. See [[ECDSA]].
- Stream ciphers such as RC4 and the one-time pad, where keystream reuse is directly exploitable. See [[One-Time-Pad]].

It does not occur with properly managed unique nonces or with misuse-resistant AEAD schemes that tolerate random nonce collisions safely.

---

## Required Conditions and Attacker Capabilities

- Two or more messages encrypted under the same key with the same nonce.
- Access to the resulting ciphertexts.
- For GCM forgery, enough reused-nonce pairs to solve for the authentication subkey, and a known plaintext-ciphertext pair.
- For stream ciphers, knowledge of one plaintext to recover the keystream.

---

## Mathematical and Technical Foundation

### Stream cipher and CTR reuse

In a stream cipher or counter mode, encryption is:

\[ C = P \oplus S \]

where $S$ is the keystream generated from the key and nonce. If the same nonce is reused, the same $S$ is used for two messages:

\[ C_1 = P_1 \oplus S, \quad C_2 = P_2 \oplus S \]

XORing cancels the keystream:

\[ C_1 \oplus C_2 = P_1 \oplus P_2 \]

An attacker who knows one plaintext obtains the other, and if both are known obtains $S$, allowing decryption of every other message under that nonce. This is the same relationship used in [[Known-Plaintext-Attacks-Crypto]].

### GCM nonce reuse and authentication loss

GCM encrypts with CTR mode and authenticates using GHASH with a subkey $H = E_K(0)$. The tag is:

\[ T = \text{GHASH}_H(A, C) \oplus E_K(J_0) \]

where $J_0$ depends on the nonce. With distinct nonces, $E_K(J_0)$ differs each time. With a reused nonce, the same $E_K(J_0)$ is used, so the XOR of two tags cancels it:

\[ T_1 \oplus T_2 = \text{GHASH}_H(A_1, C_1) \oplus \text{GHASH}_H(A_2, C_2) \]

GHASH is linear in $H$, so this equation can be solved for $H$ using a small number of reused-nonce pairs, typically one known plaintext-ciphertext pair plus a few collisions. Once $H$ is known, the attacker can forge tags for arbitrary messages under that key. This is far worse than mere plaintext leakage: it breaks integrity completely. See [[GMAC]].

### Birthday risk with random nonces

If nonces are chosen randomly from an $n$-bit space, the probability of a collision grows with the number of messages $q$ as described in [[Birthday-Attacks-Crypto]]:

\[ \Pr[\text{collision}] \approx 1 - e^{-q^2/2^{n+1}} \]

For 96-bit GCM nonces this becomes significant around $2^{48}$ messages, which is why standards limit the number of encryptions per key. Random 64-bit nonces are unsafe much sooner. NIST SP 800-38D requires nonce uniqueness and limits invocations.

---

## Attack Mechanism

- Detect nonce reuse by comparing nonces across messages encrypted with the same key.
- For stream/CTR modes, XOR the ciphertexts to obtain the plaintext XOR and recover keystream if any plaintext is known.
- For GCM, collect reused-nonce tag pairs and solve the linear GHASH equations for the subkey $H$.
- Forge authentication tags for chosen messages under the target key.
- Decrypt and manipulate messages at will.

---

## Step-by-Step Conceptual Demonstration

Objective: show how nonce reuse leaks plaintext XOR, offline.

Dependencies: Python 3.11 standard library.

The example models a stream cipher with a fixed keystream reused for two messages and shows that XORing the ciphertexts reveals the plaintext XOR.

```python
def xor_bytes(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

keystream = bytes([0x11, 0x22, 0x33, 0x44, 0x55, 0x66])
m1 = b"HELLO!"
m2 = b"SECRET"
c1 = xor_bytes(m1, keystream)
c2 = xor_bytes(m2, keystream)
leak = xor_bytes(c1, c2)
print("leak equals plaintext XOR:", leak == xor_bytes(m1, m2))
print("leak hex:", leak.hex())
print("recover m2 from known m1:", xor_bytes(leak, m1))
```

`xor_bytes` performs XOR, and the reused `keystream` cancels when ciphertexts are XORed. Expected output: True, the XOR hex value, and the recovered message "SECRET". This is illustrative and not recorded from a verified run.

Common errors include assuming a reused nonce only leaks a little data and forgetting GCM's integrity collapse. Production limits: this toy is educational; never reuse a nonce. A safe environment is an offline venv.

---

## Security Impact

Nonce reuse can lead to total loss of confidentiality and integrity. In GCM it enables both message recovery and forgery, which can allow an attacker to inject authenticated-looking data. The impact is severe because it defeats the very property AEAD is meant to provide.

---

## Detection

Detect nonce reuse by logging and checking nonces per key, alerting on duplicates. In protocols, count encryptions per key and enforce limits well below the birthday bound. Some libraries can be configured to reject repeated nonces. Random nonces should be monitored statistically. See [[Weak-Random-Number-Generation]].

---

## Prevention and Mitigation

- Never reuse a nonce with the same key. Treat this as an absolute rule. See [[Nonces]].
- Prefer deterministic counter-based nonces that guarantee uniqueness over random nonces where feasible.
- If random nonces are used, keep the number of messages far below the birthday bound and use 96-bit nonces for GCM.
- Use misuse-resistant AEAD such as AES-GCM-SIV, which tolerates nonce reuse without catastrophic failure. See [[Misuse-Resistant-Encryption]].
- Use fresh keys where possible to reset nonce state.
- Follow NIST SP 800-38D for GCM nonce requirements.

---

## Current Relevance

Nonce reuse is a highly practical and common failure in real systems, especially when developers generate nonces randomly or reset counters. It is not a threat when nonces are unique. The development of misuse-resistant AEAD reflects how serious and frequent this mistake is.

> [!important]+ Practicality statement
>
> Highly practical and catastrophic wherever nonces repeat. Not a threat with unique nonces. The defence is deterministic unique nonces, strict limits on random nonces, or misuse-resistant AEAD.

---

## Related Concepts

An implementation failure related to [[Weak-Random-Number-Generation]] and [[IV-Reuse]]. Fundamentally the same issue as [[Key-Reuse]] in stream settings. Defended by [[Nonces]], [[GCM]], [[AEAD]], and [[Misuse-Resistant-Encryption]]. Connected to the birthday bound in [[Birthday-Attacks-Crypto]].

---

## References

- National Institute of Standards and Technology. *NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*. 2007. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf — Accessed 2026-11-24.
- Adrian, D., Bhargavan, K., Durumeric, Z., Gaudry, P., Green, M., Halderman, J. A., et al. "Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice." *ACM CCS*, 2015. Accessed 2026-11-24.
- Böck, H., Zauner, A., Devlin, S., Somorovsky, J., and Jovanovic, P. "Nonce-Disrespecting Adversaries: Practical Forgery Attacks on GCM in TLS." *USENIX Security Symposium*, 2016. Accessed 2026-11-24.
- Gueron, S. and Lindell, Y. "GCM-SIV: Full Nonce Misuse-Resistant Authenticated Encryption at Under One Cycle per Byte." *ACM CCS*, 2015. Accessed 2026-11-24.
- Nir, Y. and Langley, A. *ChaCha20 and Poly1305 for IETF Protocols*, RFC 7539. IETF, 2015. https://www.rfc-editor.org/rfc/rfc7539 — Accessed 2026-11-24.
- Katz, J. and Lindell, Y. *Introduction to Modern Cryptography*, 3rd edition, Chapter 4. CRC Press, 2020. Accessed 2026-11-24.
