---
title: Key Reuse
aliases:
  - Cryptographic Key Reuse
  - Reused Key Attack
tags:
  - cryptography
  - cryptanalysis
  - key-management
  - implementation
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Reuse

> [!info]+ Key idea
>
> Using the same key for multiple purposes, protocols, or messages beyond what a scheme is designed for can collapse its security. Reusing a one-time pad keystream makes messages trivially decryptable, and reusing keys across different algorithms or contexts can leak key material or enable cross-protocol attacks.

---

## Definition and Scope

Key reuse means employing the same secret key in a way that violates the scheme's assumptions. This includes reusing a one-time pad, using one key for both encryption and authentication, reusing a key across different protocols, or reusing a key after it should have been retired.

It is an implementation and key-management failure, not a mathematical weakness in the algorithm. Strong ciphers become vulnerable when their keys are reused in ways they were not designed for. See [[Keys-and-Keyspaces]] and [[Key-and-Nonce-Generation]].

> [!warning]+ Classification
>
> Key reuse is a usage failure. The same key used correctly is secure; used incorrectly it can expose everything. The examples here use local toy values only.

---

## Historical Background

The one-time pad is information-theoretically secure only if the key is truly random, at least as long as the message, and never reused. During the Cold War, the Soviet VENONA project exploited reused one-time-pad key material to recover portions of thousands of messages, one of the most famous historical demonstrations of the danger.

In modern systems, key reuse across contexts has enabled cross-protocol attacks. If the same RSA key is used for both signing and encryption, or the same key material is used in different algorithms, an attacker can sometimes use a signature oracle to decrypt or vice versa. The principle of domain separation and using distinct keys for distinct purposes is now standard. See [[Cross-Protocol-Attacks]] and [[Key-Derivation-Functions]].

---

## Target Algorithms and Protocols

Key reuse affects:

- One-time pads and stream ciphers, where reusing a keystream exposes plaintext XOR. See [[One-Time-Pad]] and [[Nonce-Reuse-Attacks]].
- Systems that use one key for multiple purposes such as encryption and MAC without domain separation. See [[HMAC]].
- Protocols that reuse keys across versions or contexts, enabling cross-protocol attacks. See [[Protocol-Confusion]].
- Long-lived keys that should have been rotated, increasing exposure if compromised. See [[Forward-Secrecy-DH]].
- Key derivation where the same input is reused without a purpose label. See [[HKDF]].

It does not mean the algorithm is weak; it means the key is used outside its intended scope.

---

## Required Conditions and Attacker Capabilities

- Two or more uses of the same key in a way that violates uniqueness or purpose separation.
- Access to the resulting ciphertexts, signatures, or protocol transcripts.
- Some known plaintext or structure to exploit the relationship.
- For cross-protocol attacks, an interface that uses the key in a second, exploitable context.

---

## Mathematical and Technical Foundation

For a reused stream keystream:

\[ C_1 = P_1 \oplus S, \quad C_2 = P_2 \oplus S \implies C_1 \oplus C_2 = P_1 \oplus P_2 \]

This directly exposes the relationship between messages and, with one known plaintext, the keystream. This is the one-time-pad reuse failure.

For key separation, cryptographic keys should be bound to a purpose. A key derivation function with a context label produces independent subkeys:

\[ K_{\text{enc}} = \text{KDF}(K, \text{"encryption"}), \quad K_{\text{mac}} = \text{KDF}(K, \text{"authentication"}) \]

If the same $K$ is used directly for both, an attacker may exploit the MAC as an oracle against encryption or vice versa. See [[HKDF]].

In public-key settings, using the same RSA key for signing and encryption can be dangerous because the mathematical operations are related; a signature on a chosen value can sometimes be converted into a decryption. Proper padding schemes and separate keys prevent this. See [[RSA-Padding]].

> [!note]+ Key versus nonce
>
> Reusing a nonce under the same key is catastrophic; reusing a key with fresh nonces is normally fine. The danger arises when the key is used in a context where uniqueness or purpose separation is required, such as a one-time pad or a key shared across protocols.

---

## Attack Mechanism

- Detect that the same key is used in multiple contexts or that a keystream repeats.
- For stream/OTP reuse, XOR ciphertexts to get plaintext relationships and recover messages.
- For cross-purpose reuse, use an oracle in one context to attack the other.
- For long-lived keys, exploit any compromise to decrypt all historical traffic.
- Recover plaintext or keys and expand the compromise.

---

## Step-by-Step Conceptual Demonstration

Objective: show one-time-pad keystream reuse exposing two messages, offline.

Dependencies: Python 3.11 standard library.

```python
def xor_bytes(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

pad = bytes([0x1A, 0x2B, 0x3C, 0x4D, 0x5E])
m1, m2 = b"ATTACK", b"RETIRE"
c1, c2 = xor_bytes(m1, pad[:6]), xor_bytes(m2, pad[:6])
leak = xor_bytes(c1, c2)
print("leak equals plaintext XOR:", leak == xor_bytes(m1, m2))
print("recover m2 from known m1:", xor_bytes(leak, m1))
```

`pad` is a reused one-time pad (insecure on purpose), and XORing ciphertexts cancels it. Expected output: True and b'RETIRE'. This is illustrative and not recorded from a verified run.

Common errors include thinking a long random key can be reused safely — only a true one-time pad with a single use is information-theoretically secure. Production limits: this toy is educational; never reuse a one-time pad. A safe environment is an offline venv.

---

## Security Impact

Key reuse can expose all messages protected by the reused key, enable forgery, and defeat forward secrecy if long-lived keys are reused instead of ephemeral ones. In the one-time-pad case the confidentiality guarantee disappears entirely.

---

## Detection

Detect key reuse by tracking key identifiers and ensuring each key is used in a single context and retired appropriately. In protocols, check that ephemeral keys are fresh and that derived subkeys include domain labels. Monitor for the same key appearing in multiple systems or after its intended lifetime.

---

## Prevention and Mitigation

- Never reuse a one-time pad or stream keystream. See [[One-Time-Pad]].
- Use domain separation and distinct derived keys for different purposes. See [[HKDF]] and [[Key-Derivation-Functions]].
- Use separate keys for encryption and authentication rather than one key for both.
- Rotate keys according to a defined lifecycle and prefer ephemeral keys with forward secrecy. See [[Forward-Secrecy-DH]] and the key-management notes in Module 7.
- Use AEAD with unique nonces so a key can safely protect many messages. See [[AEAD]].

---

## Current Relevance

Key reuse is a highly practical failure in systems that confuse nonces with keys, reuse keys across protocols, or fail to rotate keys. It is not a threat when keys are generated fresh, separated by purpose, and managed over a proper lifecycle. Domain-separated KDFs and forward secrecy are the standard defenses.

> [!important]+ Practicality statement
>
> Highly practical when a key is reused as a one-time pad or across purposes. Not a threat when keys are unique per purpose and nonces are fresh. The defence is key separation, rotation, and AEAD.

---

## Related Concepts

A key-management failure related to [[Nonce-Reuse-Attacks]], [[IV-Reuse]], and [[Weak-Random-Number-Generation]]. The one-time-pad case is in [[One-Time-Pad]]. Cross-purpose issues connect to [[Cross-Protocol-Attacks]] and domain separation in [[HKDF]]. Positive practices in the key-management notes in Module 7.

---

## References

- Menezes, A. J., Oorschot, P. C. van, and Vanstone, S. A. *Handbook of Applied Cryptography*, Chapters 1 and 7. CRC Press, 1996. http://cacr.uwaterloo.ca/hac/ — Accessed 2026-11-24.
- National Institute of Standards and Technology. *NIST SP 800-57 Part 1 Revision 5: Recommendation for Key Management*. 2020. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf — Accessed 2026-11-24.
- Krawczyk, H. *Cryptographic Extraction and Key Derivation: The HKDF Scheme*. Cryptology ePrint Archive, Report 2010/264, 2010. https://eprint.iacr.org/2010/264 — Accessed 2026-11-24.
- Krawczyk, H., Eronen, P., and Rescorla, E. *HMAC-based Extract-and-Expand Key Derivation Function (HKDF)*, RFC 5869. IETF, 2010. https://www.rfc-editor.org/rfc/rfc5869 — Accessed 2026-11-24.
- Kahn, D. *The Codebreakers: The Story of Secret Writing*. Macmillan, 1967. Accessed 2026-11-24.
- Rescorla, E. *The Transport Layer Security (TLS) Protocol Version 1.3*, RFC 8446. IETF, 2018. https://www.rfc-editor.org/rfc/rfc8446 — Accessed 2026-11-24.
